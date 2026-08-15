# 메이플 스테이지 RPG (가제) — 메이플스토리풍 사이드뷰 액션 RPG × 방치형 성장 design doc (GDD)

> 🔖 **AI note — resuming?** 새 세션에서 이 문서를 이어서 작업한다면 먼저 `msw-planning` 스킬을 로드하고 resume 플로우(`Archive/As-built.md` + 이 GDD 읽기 → 상태 재구성 → 워크스페이스 정합 확인)를 따르세요. 이 문서만 보고 바로 구현에 들어가지 마세요.
> 이 프로젝트의 **as-built 실상**은 프로젝트 루트 `project_status.md`가 단일 소유자입니다 (`Archive/As-built.md`는 그 포인터).
>
> Last updated: 2026-08-12 (맵 밀도 A안 · 리스폰 7.5초 확정 / Phase 0 상세계획 작성) / Stage: **Phase 0 상세계획 완료 → 구현 대기**
> 진행 중인 Phase 문서: [MapleStageRPG-M1-Phase0.md](MapleStageRPG-M1-Phase0.md)
>
> ✅ CoreVersion 정합 완료 — `Environment/config` = `26.7.0.0`, 불일치 경고 해소됨. 구현 작업 가능.
> ⚠️ `project_status.md` §1의 `CoreVersion: 26.5.0.0` 표기는 stale — 갱신 필요.

---

## 1. One-line concept

> "스테이지를 하나씩 올라가며 중간보스·보스를 뚫고, 접속하지 않은 시간에도 대신 사냥이 굴러가는 — 메이플스토리풍 사이드뷰 액션 RPG."

**장르 그라운딩**: Action RPG(High) × Idle RPG(Medium) × Boss-raid RPG(High) 하이브리드.
`#real-time-combat` `#stage-clear` `#boss-fight` `#leveling` `#gear-enhance` `#loot-drop` `#offline-rewards` `#rarity-system` `#dungeon-exploration` `#rising-difficulty` `#multiplayer-co-op`(M2)

> **마일스톤 번호 주석**: `Archive/MapleIdle-M1-GDD.md`는 **폐기된 별개 기획**(방치형 전용)이라 번호를 승계하지 않고, 이 게임 슬러그(`MapleStageRPG`)의 첫 마일스톤으로 M1을 부여함.

---

## 2. Key decisions (immutable baseline)

| Item | Decision | Notes |
|---|---|---|
| Camera/map mode | **MapleTile (`TileMapMode = 0`)** | Body = `RigidbodyComponent`, 지형 = `FootholdComponent`. **이미 구축·검증 완료** (map01~04, BossMap01 전부). 변경 대상 아님 |
| Player | DefaultPlayer 기반 + 커스텀 컴포넌트 15개 | `Global/DefaultPlayer.model`은 이 프로젝트의 **명시적 예외**로 편집 허용 (커밋 상태에서만) |
| Session length | 짧은 접속(사냥·보스 도전) + 미접속 시간 오프라인 정산 | "접속해서 뚫는다 / 안 해도 쌓인다" 2축 |
| Player count | **스테이지 진행·일반 보스 = 싱글** / **특수 보스던전 = 멀티** (M2) | 서버 권위 + `@Sync` 기존 구조 유지. **파티 시스템은 M1에서 구현하지 않되, 진행도·보상 귀속 API를 `owner` 단위로 잡아 승격 가능한 seam만 남긴다** (§4-멀티 확장 여지) |
| 보스 약화 방식 | **플레이어 데미지 증가** (보스 HP는 불변) | `DamageCalcLogic`에 이미 seam 존재 → 최저 비용. 보스 HP를 플레이어별로 바꾸면 `@Sync` 몬스터 HP 구조와 충돌 |
| Priority | **성장 곡선의 신뢰성 > 콘텐츠 볼륨** | "강해지는 게 체감되는가"가 유일한 성공 판정 기준 |
| 데이터 소유권 | **CSV(UserDataSet)가 밸런스의 단일 소유자** | 스테이지·몬스터·드랍·던전 전부. 밸런싱에 코드 수정 0줄 |
| **스테이지 구조** | **10 챕터 × 서브 10 = 100 스테이지** (`1-1`~`10-10`), 이후 챕터 단위 계속 확장 | 기존 `StageId = Chapter × 1000 + Sub` 패킹 그대로. **서브 10개는 챕터당 상한 999 대비 여유 충분** |
| **오프라인 보상 산식** | **몬스터 드랍값 × 맵 밀도 × 리스폰 주기에서 파생** (아래 §4-6) | ⚠️ 기존 `ExpPerHour`/`MesoPerHour` **수기 상수 방식에서 변경됨** — §9 참고 |
| 오프라인 지급 비율 | **일반 50% / 월정액 70%** (기본 방치 보상 대비) | ✅ 이미 구현·검증됨. 변경 없음. "방치가 실제 사냥보다 유리하면 안 된다"가 근거 |
| **던전 입장 제한** | **던전마다 일일 무료 3회** + 추가 입장권(던전 스테이지 클리어 보상 / 아이템 구매) | 두 경로는 **독립 계산** — 무료 횟수는 카운터, 추가 입장은 아이템 소모 |

---

## 3. Core loop (one session)

```
접속
 └→ (미수령 오프라인 보상 있으면) 수령 팝업 → 메소/경험치/아이템 수령
 └→ 현재 스테이지 사냥터 입장
      └→ 몬스터 사냥 → 메소·경험치·아이템 드랍 (스테이지가 높을수록 더 좋고 더 많이)
      └→ 누적 킬 수 증가 → 그 스테이지 중간보스/보스에 대한 데미지 보너스 상승
 └→ 중간보스 도전 → 처치 시 보스 게이트 해제
 └→ 보스 도전 → 처치 시 다음 스테이지 포탈 해제 (보스룸 입구는 영구 잠금)
 └→ (막히면) 던전으로 이탈: 메소/경험치/아이템/명성 던전에서 성장 재화 수급
 └→ 획득 재화로 성장: AP 분배 · 스킬 습득 · 장비 강화(스타포스) · 잠재/추가옵션 재설정(큐브)
 └→ 접속 종료
      ─── 미접속 시간 경과 ───
      └→ 재접속 → 최고 도달 스테이지 기준으로 경과시간 × 비율 정산 (구간당 24h 상한, 미수령분 누적)
```

**패배 조건 없음.** 벽은 "보스를 못 뚫는다"로만 나타나고, 해법은 세 갈래 — ① 더 사냥해서 보스 약화 ② 던전에서 성장 재화 ③ 방치 정산.

---

## 4. Core systems

### 4-1. 스테이지 (진행의 척추)
- **구조: 10 챕터 × 서브 10 = 100 스테이지** (`1-1` ~ `10-10`). 이후 **챕터 단위로 계속 확장**(11장, 12장 …).
- `StageId = Chapter × 1000 + Sub` 정수 패킹(`1-1` → 1001, `10-10` → 10010). **정렬 보존** → "최고 도달"이 `math.max` 하나.
  - ✅ 서브 10개는 **챕터당 상한 999**에 한참 못 미치므로 `StageIdBase` 상향 불필요. 챕터 수는 사실상 무제한.
- 스테이지가 소유하는 값: `Name` / `MapId` **(기존)** + **몬스터 스케일 / 맵 밀도 / 드랍 테이블 / 보스·중간보스 키 (신규)**.
  - ⚠️ `ExpPerHour` / `MesoPerHour`는 **수기 상수에서 파생값으로 성격이 바뀐다** — §4-6 참고.
- 진행 판정: `PlayerStageProgress.MaxStageId` (DB 저장, 되돌아가도 수입 안 줄어듦).
- **챕터 = 보스 단위**로 잡는다: 서브 1~9는 사냥터, 중간보스는 중간(예: 서브 5), **챕터 보스가 다음 챕터 게이트**.
- 🔴 **현재 `EnterMap` 호출부가 0개라 전원 1-1 고정** — Phase 0에서 배선.
- 📌 **100 스테이지에 맵 100개를 만들 수는 없다.** 맵 재사용 + 스테이지별 몬스터 스케일 주입이 전제이며, 이것이 §4-2가 필수인 이유.

### 4-2. 몬스터 스케일링 (신규)
- 현재 몬스터 값(`MaxHp`/`ExpReward`/`MesoReward`/`DropItemId`)은 **`.model` 개별 하드코딩**. 스테이지가 수십 개가 되면 `.model`도 수십 개가 되고 밸런싱이 불가능해짐.
- → **`StageMonsterDataSet.csv`** 신설: 스테이지별 HP·공격력·Exp·Meso·아이템레벨 배율. `Monster` 공용 베이스는 그대로 두고 **스폰 시 값 주입 지점만 추가**.
- 원칙 유지: **새 몬스터 추가 = `.model` 1개, 스크립트 0개.**

### 4-3. 드랍 (신규 통합)
- 현재 드랍은 **몬스터별**이라 "이 스테이지에서 뭐가 떨어지는가"라는 공유 데이터가 존재하지 않음.
- → **`StageDropDataSet.csv`** 신설. **몬스터 드랍 · 오프라인 정산 드랍 · 보스 드랍 · 특수아이템(큐브/강화주문서)을 한 테이블로 흡수.**
- 스테이지가 오를수록: 아이템 레벨 ↑ · 드랍 확률 ↑ · 특수아이템 등장.
- 지급은 전부 `_PlayerRewardLogic` 단일 창구, 수치는 전부 `RewardCalcLogic` 3 seam 경유(획득량 버프가 자동 적용됨).

### 4-4. 보스 / 중간보스 게이트
- 기존 `BossPortalComponent` 패턴 그대로 재사용: `BossKey` · `BossesRemaining` · `CloseOnUnlock`(1회성 보스전) · `PlayerBossProgress`(DB, 재접속 재현).
- **2단 게이트 구성**: 중간보스 게이트 → 보스 게이트 → 다음 스테이지 포탈. 스크립트 신규 없이 배치+프로퍼티로 성립하는지 Phase 1에서 검증.

### 4-5. 누적 사냥 → 보스 약화 (신규)
- **`PlayerStageKillCount`** (영속 컴포넌트): 스테이지별 누적 킬 수.
- 킬 수 → **플레이어의 대(對)보스 데미지 배율**로 환산, `DamageCalcLogic`의 보스 데미지 seam에 합산.
- 사양: **상한 있음**(무한 누적 금지) · 스테이지별 독립 · 보스 처치 후 리셋 여부는 §8 미정.
- 오프라인 정산이 킬 수를 쌓을지 여부도 §8 미정 (쌓으면 방치만으로 보스가 뚫리므로 신중).

### 4-6. 오프라인 보상 — **산식 확정 (2026-08-12)**

**기본 골격은 유지**: 경과시간(구간당 24h 상한) × 기본 방치 보상 × 지급 비율 × 영구 버프. 미수령분 누적, 로그인 시 1회만 계산. ✅ 실기 검증 완료.
**바뀌는 것은 "기본 방치 보상"을 어디서 얻는가** — 수기 상수(`ExpPerHour`)에서 **몬스터 데이터로부터의 파생값**으로.

```
① 분당 처치 수 = 맵 몬스터 수 × (60 / 리스폰 주기초)
     예) 20마리, 30초 리젠 → 20 × (60 / 30) = 40 마리/분

② 기본 방치 보상(분당) = 분당 처치 수 × 몬스터 1마리 기대값
     메소   = 40 × 300              = 12,000 메소/분
     경험치 = 40 × ExpReward
     아이템 = 40 회 롤 × 드랍률       (큐브 5% → 기대 2개/분)

③ 최종 지급 = ② × (월정액 0.7 / 일반 0.5) × 영구 버프(isOffline=true)
```

- **기준 스테이지 = 플레이어가 도달한 최고 스테이지** (기존 `MaxStageId` 그대로).
- **왜 0.5 / 0.7인가**: 방치 효율이 실제 사냥과 같아지면 접속할 이유가 사라진다. 방치는 **하한 보장**이지 최적 전략이 아니다.

**이 산식이 요구하는 것 3가지**

| # | 요구 | 설계 판단 |
|:-:|---|---|
| 1 | 몬스터 1마리 기대값(메소·경험치·드랍률) | `StageMonsterDataSet` + `StageDropDataSet` (§4-2, §4-3)이 그대로 입력값. **온라인 사냥과 같은 데이터를 읽으므로 두 값이 어긋날 수 없음** |
| 2 | 맵 몬스터 수 · 리스폰 주기 | ⚠️ **결정 필요 (Phase 0)** — 아래 2안 |
| 3 | 아이템 기대 개수의 소수부 처리 | 기대 2.4개 → **2개 확정 + 40% 확률로 1개 추가**. 절사하면 저확률 아이템이 영원히 안 나옴 |

**② 맵 밀도 — A안 확정 (2026-08-12)**

**런타임 자동 집계** (`StageFarmRateLogic`, `@Logic` 신규): 월드 부팅 시 각 맵의 `Monster` 엔티티를 세어 스테이지별 분당 기대값을 산출한다.
`BossPortalRegistryLogic`이 쓰는 **"Static Room의 모든 맵은 플레이어 접속 전에 `OnBeginPlay` 완료"** 특성 위에 성립 — 이미 검증된 패턴이며, **실제 배치와 절대 어긋나지 않는다.**

> `ExpPerHour`/`MesoPerHour` 컬럼은 **제거하거나 "0이면 자동, 값이 있으면 수동 오버라이드"로 격하**한다. 두 소유자가 공존하는 상태가 가장 나쁘다 — 단일 소유자 원칙 위반.

**리스폰 규칙 — 확정 (2026-08-12)**
- 맵마다 **젠 위치가 고정**돼 있고, **7.5초** 주기로 그 위치를 채운다. **그 위치의 몬스터가 살아있으면 재젠하지 않는다.**
- ✅ **현재 `Monster.mlua` 구현이 이미 이 방식이다** — `OnBeginPlay`가 `SpawnPos`를 기록하고 `Respawn()`이 그 좌표로 되돌린다. **엔티티 1개 = 젠 위치 1개**이고 살아있는 동안엔 리스폰 타이머가 존재하지 않는다. → 새 스폰 시스템 불필요, `RespawnDelay` 값만 7.5로 통일.
- ✅ **재젠 간격 = `RespawnDelay` 단독.** `CorpseDuration`(1.2초)은 시체 숨김용 **병렬** 타이머라 합산되지 않는다. (⚠️ `CorpseDuration > RespawnDelay`가 되면 살아있는데 안 보이는 버그)
- → **분당 처치 수 = 젠 위치 수 × (60 / 7.5) = 젠 위치 수 × 8**

**🔴 집계에서 제외할 것 3종** (빠뜨리면 방치 보상이 조용히 부풀려짐)

| 제외 | 이유 |
|---|---|
| `IsPracticeTarget = true` | 죽지 않음 — 훈련용 더미가 수급을 만들어냄 |
| `IsBoss = true` | 1회성 처치, 반복 수급 아님 |
| `RespawnOn = false` | 죽으면 `Destroy()` — 지속 수급원 아님 |

**⚠️ 스테이지 : 맵은 1:1이 아니다.** 100 스테이지에 맵 100개를 만들 수 없고, 현재도 2-1/2-2는 `MapId`가 비어 있다.
→ 집계는 **맵 단위**로 하고 **스테이지 배율을 곱해** 스테이지 값을 낸다. **배율 테이블은 Phase 1(`StageMonsterDataSet`)이지만, 곱하는 자리(seam)는 Phase 0에서 만든다** — 안 그러면 Phase 1에서 이 Logic을 다시 뜯어야 한다.

**⚠️ 캘리브레이션 필요.** `N × 8`은 "젠되자마자 즉시 처치"를 가정한 **이론 최대치**다. 실제 사냥은 이동·타겟팅 때문에 못 미치므로, 이론 최대의 50%가 **실제 사냥 대비로는 50%보다 높을 수 있다** — 설계 의도(방치 < 사냥) 위반. Phase 0에서 실측해 실효율 계수를 정한다.

**아이템 지급 확장** (기존 미지원)
- 현재 `PendingExp/Meso/Seconds/StageId/Subscribed`가 전부 스칼라(`@TargetUserSync`)라 가변 길이 목록을 못 담음.
  → 이미 검증된 `GearOptionLinesStruct` **문자열 직렬화 패턴** 재사용 + DB 키 `"PI"` 추가.
- ⚠️ **누적 병합 필수** — 같은 ItemId는 Count 합산, 다른 ItemId는 append. 덮어쓰면 과거 결함(미수령분 소멸)을 아이템에서 재현함.
- ⚠️ **인벤 만실 대비** — 수령은 `GrantItemsAtomic`(전부 아니면 전무). 실패 시 `ClearPending()` 하지 말 것.

### 4-7. 성장 (플레이어가 강해지는 축)
| 축 | 상태 |
|---|---|
| 레벨 / AP 분배 | ✅ 완성 (200레벨 곡선, DB 저장) |
| 장비 스타포스 / 잠재 / 추가옵션 | ✅ **로직 완성** — UI만 없음 |
| 스킬 습득 / SP | ✅ 완성 — **시전·쿨다운·데미지 적용이 없음** |
| MP | ❌ 파생값만 (`GetMaxMp()/GetMp()` 단일 소유자 확보 → 교체 지점 1곳) |
| 크리티컬 / 보스데미지 | ❌ seam만. **잠재옵션은 이미 이 값들을 굴리고 있음** — 데미지 공식이 읽기만 하면 됨 |
| 획득량 버프 (메소/경험치/아이템) | ⚠️ 배선 완성, **`SetSource` 생산자 0개 → 전원 0%** |
| 큐브 / 강화주문서 | ❌ 아이템↔로직 연결 없음 (`ItemUseLogic` 핸들러 1줄이면 연결) |

### 4-8. 던전 (성장 재화 공급처, 신규) — **입장 규칙 확정 (2026-08-12)**

- **공통 프레임워크 1벌**로 만들고 던전 종류·난이도는 CSV 행으로 (몬스터 공용 베이스와 같은 철학).
- 종류: **메소 던전 / 경험치 던전 / 아이템 던전 / 명성 던전**.
- **명성(Fame)** = 신규 재화 → `ResourceTypeEnum` 확장 (현재 `Meso=1`/`Dia=2`).

**던전에도 스테이지 축이 있다** (본편 스테이지와 별개)
- `DungeonDataSet.csv`는 **`DungeonType` × `DungeonStage` 2차원**. 단계가 오를수록 **적이 강해지고 지급량이 늘어난다.**
- 상위 단계 개방 조건 = 이전 단계 클리어 (+ 본편 스테이지/레벨 요구치).
- 본편 `StageMonsterDataSet`과 **같은 스케일 축을 재사용**한다 — 던전용 밸런스 테이블을 따로 만들면 두 곡선이 갈라진다.

**입장 제한 — 2경로 독립**

| 경로 | 규칙 | 구현 |
|---|---|---|
| **일일 무료** | **던전마다 하루 3회** | `PlayerDungeonEntry`(영속 컴포넌트) — 던전별 카운터 + 마지막 리셋 시각. 서버 시각 기준 일일 리셋 (`DateTimeLogic`) |
| **추가 입장권** | ① 던전 스테이지 클리어 보상 ② 아이템 구매 | **소모 아이템**으로 처리 → 기존 `ItemUseLogic` / `PlayerInventory` / `ItemFactoryLogic` 재사용, 신규 재화 불필요 |

> **두 경로를 절대 하나로 합치지 말 것.** 무료 3회를 "입장권 3장 지급"으로 구현하면 리셋 시각에 미사용분이 사라지는지/쌓이는지가 즉시 애매해지고, 인벤 만실이면 무료 입장이 막히는 사고가 난다. **무료는 카운터, 추가는 아이템** — 서로 모르는 채로 둔다.

**⚠️ 선행 조사 (Phase 4-1)**: MSW의 World instance/Room 구조에서 "혼자 들어가는 던전 인스턴스"가 성립하는가. 불가하면 대안 = 맵 공유 + 개인별 스폰/보상 귀속. 결론을 이 문서에 기록할 것.

### 4-9. UI
- 전부 **정적 `.ui` + `UIManager` 등록** 방식으로 통일됨 (런타임 스폰 폐기). 창 하나 = 독립 root UIGroup 하나.
- 신규 창 추가 = `Register` / `BindCloseButton` / `BindToggleKey` / `Track` **4줄**.
- 신규 필요: 강화·잠재 창 · 던전 목록/결과 창 · 오프라인 수령창의 아이템 슬롯 영역(스킬창의 "고정 슬롯 풀 재사용" 패턴).

### 4-10. 멀티 확장 여지 (M1에서는 구현하지 않음)
M1은 전 구간 싱글 전제로 진행하되, **나중에 파티로 승격할 때 재작성이 발생하지 않도록** 아래 두 가지만 지킨다:
1. 던전/레이드의 **입장 · 클리어 판정 · 보상 귀속**은 `player` 하나를 직접 박지 말고 **"소유자(owner) 1개 = 현재는 1인"** 형태로 서명을 잡는다. 파티가 생기면 owner가 파티로 바뀔 뿐 호출부는 무수정.
2. 진행도(`PlayerStageProgress` / `PlayerBossProgress` / `PlayerStageKillCount`)는 **플레이어 귀속을 유지**한다. 파티 사냥터가 생겨도 개인 진행도는 개인 것이어야 함.
> 그 이상(파티 결성 UI, 파티 인스턴스 맵, 보상 분배 규칙)은 §8 Deferred → M2.

---

## 5. System ↔ MSW mapping (real implementation)

| Game system | MSW implementation | 현재 |
|---|---|---|
| 스테이지 식별·표기 | `StageLogic` (`@Logic`) — Pack/Format/Parse 단일 소유자 | ✅ |
| 스테이지 데이터 | `StageDataSet.csv` (UserDataSet) + `StageDataLogic` (`@Logic`) | ✅ (곡선 재설계 필요) |
| 스테이지별 몬스터 스케일 | **`StageMonsterDataSet.csv`** + `Monster` 값 주입 | 🔴 신규 |
| 드랍 테이블 | **`StageDropDataSet.csv`** + `RewardCalcLogic` seam | 🔴 신규 |
| 플레이어 진행도 저장 | `PlayerStageProgress` / `PlayerBossProgress` (`@Component`, DataStorage) | ✅ |
| 누적 킬 → 보스 약화 | **`PlayerStageKillCount`** (`@Component`, DB) → `DamageCalcLogic` 보스 seam | 🔴 신규 |
| 몬스터 공용 동작 | `Monster` + `MonsterAI` (`@Component`) — 차이는 전부 `.model` 값 | ✅ |
| 데미지 | `DamageCalcLogic` (`@Logic`) 단일 소유자 — Skill/Critical/Defense/Boss seam | ✅ (seam 미활성) |
| 보상 수치 | `RewardCalcLogic` (`@Logic`) 단일 소유자 — Meso/Exp/Item 3 seam + `isOffline` | ✅ |
| 지급 실행 | `PlayerRewardLogic` (`@Logic`) 단일 창구 — Exp/Resource/Item/Bundle/Atomic | ✅ |
| 획득량 버프 | `PlayerRateBonus` (`@Component`) 영구/시간제 분리 | ⚠️ 생산자 0개 |
| 보스 게이트 | `BossPortalComponent` + `BossPortalRegistryLogic` (`@Logic`) + `EntityRef` | ✅ |
| 오프라인 정산 | `OfflineRewardLogic` (`@Logic`) + `PlayerOfflineReward` (`@Component`, DB) | ✅ (아이템 미지원) |
| 던전 프레임워크 | **`DungeonDataSet.csv`** + 던전 맵 `@Component`(맵 스코프) + 진입 `@Logic` | 🔴 신규 |
| 명성 재화 | `ResourceTypeEnum` 확장 + 기존 `PlayerResource` | 🔴 신규 |
| 플레이어 사망/부활 | `PlayerComponent:ProcessDead/ProcessRevive` (msw-defaultplayer) | 🔴 신규 |
| 스킬 시전·쿨다운 | `PlayerSkill` + `PlayerAttack` 계열 + `DamageCalcLogic:ApplySkillCoefficient` | 🔴 신규 |
| 저장 | `PlayerDBManager` — **→ `PlayerDataRegistry` 등록제로 전환 예정** | ⚠️ 9개 하드코딩 |
| UI 전반 | `.ui` + UIBuilder + `UIManager` (`@Logic`) 등록제 | ✅ |
| 지형 / 엔티티 배치 | `.map` + MapBuilder (`FootholdComponent`) | ⚠️ map04 발판 0개 |

---

## 6. Roadmap (Phases) — M1 스코프

> 상태: ⬜ 미착수 · 🟡 구현됨(미검증) · ✅ 검증 완료.
> **M1 = Phase 0~4** (스테이지 진행 + 성장 체감 + 방치 + 던전).
> **특수 보스던전 / 멀티 / 수익화는 §8 Deferred → M2.**

### Phase 0 — "기준선 확보" (다른 모든 작업의 선행조건)
> 📄 상세 계획: [MapleStageRPG-M1-Phase0.md](MapleStageRPG-M1-Phase0.md) — 태스크별 검증 기준·의존관계·참조 스킬
- ✅ **CoreVersion 정합** — `Environment/config` = `26.7.0.0`, 불일치 경고 해소 확인 (2026-08-12)
- ✅ **T1 리스폰 주기 7.5초 통일** + 재젠 규칙 실측 검증 (2026-08-12) — `Snail.model` + `map01/Snail01` 양쪽 패치, 스크립트 수정 0줄
- ✅ **T2 `StageFarmRateLogic` 신설** (2026-08-12) — 젠 위치 자동 집계 → 스테이지별 분당 기대값 + 스테이지 배율 seam. map01~04에 젠 위치 **각 30개** 배치 완료
- ✅ **T3 `ExpPerHour`/`MesoPerHour` 지위 정리** (2026-08-12) — **선택적 오버라이드로 격하**(0 = 맵에서 집계), `OfflineRewardLogic`이 `GetEffectivePerMinute`을 읽도록 배선 완료
- 🟡 **T4 스테이지 100개 골격 + 수급 곡선 설계** (2026-08-13) — `StageDataSet.csv` 100행(+`Difficulty`/`BossDifficulty`/`RewardScale`), 레벨 곡선 `727×L²`로 교체(지수→다항식), `ApplyStageScale` 실동작. **⚠️ 실효율 캘리브레이션과 체감은 미검증 — 사용자 실측 필요**
- ✅ **T5 맵 이동 ↔ 스테이지 배선** (2026-08-12) — 포탈이 아니라 **플레이어 `OnMapEnter` 훅**에 배선(부활·GM이동·던전입장까지 구조적으로 포함). 전원 1-1 고정 해소
- ✅ **T6 `PlayerDataRegistry` 도입** (2026-08-12) — 4개 블록 하드코딩 → **레지스트리 1곳**. 저장/로드 왕복 회귀 없음 확인
- ✅ **T7 문서 정합** (2026-08-12) — `project_status.md`를 **as-built 전용**으로 정리. 순서 소유권을 이 GDD로 일원화(§6 축약), CoreVersion·map04 발판·메소 오버라이드 등 드리프트 5건 해소

### Phase 1 — "스테이지를 실제로 올라간다"
> 📄 상세 계획: [MapleStageRPG-M1-Phase1.md](MapleStageRPG-M1-Phase1.md) — ⚠️ **착수 전 T1(맵 재사용 규약) 결정 필요**
- ⬜ **`StageMonsterDataSet.csv`** 신설 + `Monster` 값 주입 경로 (스테이지별 HP·공격력·Exp·Meso·아이템레벨)
- ⬜ **`StageDropDataSet.csv`** 신설 — 몬스터/보스/오프라인/특수아이템 드랍 테이블 통합
- ⬜ **플레이어 사망/부활** — `ProcessDead`/`ProcessRevive` + 부활 지점 + 페널티 정책
- ⬜ **중간보스 → 보스 2단 게이트** — `BossPortalComponent` 프로퍼티 조합으로 성립하는지 검증, 안 되면 최소 확장
- ⬜ **map04 지형 제작 + 포탈 좌표 정합** ⚠️ Maker 타일 툴, 사용자 작업 (현재 유일한 진행 차단 요소)
- ⬜ **1챕터 전체(1-1~1-10) 구성** — 사냥터 9 + 중간보스(1-5) + 챕터 보스(1-10) + 2챕터 게이트가 **데이터만으로** 굴러가는지 확인. 이게 성립하면 나머지 9챕터는 CSV 복제
- ⬜ **맵 재사용 규약 확정** — 스테이지 100개 : 맵 N개 대응 방식 (한 맵을 여러 스테이지가 공유할 때 몬스터 스케일을 어떻게 주입할지)
- ⬜ 샘플/테스트 엔티티 정리 — `BossMap01`의 거대버섯(HP 100 테스트 보스), 훈련용 더미 등 실제 맵 조사 후 식별·제거 판단

### Phase 2 — "강해지는 게 체감된다"
- ⬜ **MP 시스템** — `PlayerStat:GetMaxMp()/GetMp()` 본문 교체 (표시 코드 무수정)
- ⬜ **스킬 실효** — 단축키 시전 + 쿨다운 + `SkillData.Damage` → `ApplySkillCoefficient` + `MpCost` 소모
- ⬜ **크리티컬 / 보스 추가데미지 활성** — 잠재옵션의 `CritRate`/`CritDamage`/`BossDamage`를 `DamageCalcLogic`이 읽도록
- ⬜ **강화 / 잠재 UI** — `RequestEnhanceGear` / `RequestRerollPotential` / `RequestRerollBonusOption` + `GetNextEnhanceCost`
- ⬜ **큐브 / 강화주문서 아이템화** — `ItemUseLogic` 핸들러 + `ItemDataSet` 행 → 기존 강화/재설정 로직 호출
- ⬜ **`PlayerRateBonus` 첫 생산자** — `GearStatCalcLogic` 재계산 지점에서 `SetSource("Gear", ...)`. 이 순간 사냥·오프라인 획득량 옵션이 동시에 실동작

### Phase 3 — "안 해도 쌓이고, 많이 하면 유리하다"
- ⬜ **오프라인 산식 구현** (§4-6) — 분당 처치 수 × 몬스터 기대값 → 메소/경험치/아이템. Phase 0에서 정한 맵 밀도 소스(A/B안) 적용
- ⬜ **아이템 기대 개수 소수부 처리** — 기대 2.4개 → 2개 확정 + 40% 확률 1개 (절사 금지)
- ⬜ **오프라인 보상 아이템 지급** — `PendingItems` 문자열 직렬화 + DB 키 `"PI"` + **누적 병합**(같은 ItemId는 Count 합산)
- ⬜ **오프라인 수령 UI 아이템 영역** — 가변 개수 → 고정 슬롯 풀 재사용 패턴
- ⬜ **온라인/오프라인 수급 교차검증** — 같은 스테이지에서 실제 1분 사냥 vs 오프라인 1분 정산이 **50%/70% 비율대로** 나오는지 실측. 두 경로가 같은 데이터를 읽는지 확인하는 유일한 방법
- ⬜ **`PlayerStageKillCount`** 신설 (스테이지별 누적 킬, DB 저장, Registry 등록)
- ⬜ **누적 킬 → 대보스 데미지 배율** — `DamageCalcLogic` 보스 seam에 합산, **상한 적용**
- ⬜ **약화 상태 표시** — 보스 게이트/HUD에 현재 킬 수와 보너스 노출 (안 보이면 보상이 아님)

### Phase 4 — "막히면 갈 곳이 있다"
- ⬜ **인스턴스 선행 조사** — MSW World instance/Room에서 개인 던전이 성립하는지 확인, 결론을 이 문서에 기록
- ⬜ **명성(Fame) 재화 추가** — `ResourceTypeEnum` 확장 + HUD 표시
- ⬜ **던전 공통 프레임워크** — `DungeonDataSet.csv` (`DungeonType` × `DungeonStage` 2차원: 개방 조건/제한 시간/웨이브/적 스케일/보상) + 진입 `@Logic` + 던전 맵 `@Component`
- ⬜ **`PlayerDungeonEntry`** 신설 — 던전별 일일 무료 3회 카운터 + 마지막 리셋 시각 (DB 저장, Registry 등록)
- ⬜ **일일 초기화** — 서버 시각 기준 리셋 (`DateTimeLogic`). ⚠️ 로그인해 있는 중에 날짜가 넘어가는 경우도 처리
- ⬜ **추가 입장권 아이템** — `ItemUseLogic` 핸들러 + `ItemDataSet` 행. **무료 카운터와 독립 경로**(§4-8)
- ⬜ **던전 스테이지 진행** — 클리어 시 다음 단계 개방 + 클리어 보상에 입장권 포함
- ⬜ **던전 4종 구성** — 메소 / 경험치 / 아이템 / 명성 (프레임워크 위에 CSV 행)
- ⬜ **던전 UI** — 목록 · 단계 · **남은 무료 횟수 / 보유 입장권** · 결과창 (`UIManager` 4줄 패턴)

---

## 7. Data-driven

**밸런스의 단일 소유자는 CSV(UserDataSet)다.** 스테이지가 수십 개로 늘어나는 이 게임에서 값이 코드나 `.model`에 흩어지면 밸런싱이 불가능해진다.

| 데이터셋 | 소유하는 것 | 상태 |
|---|---|---|
| `10BasicStatDataSet.csv` | 레벨 곡선 (200레벨, ×1.05) | ✅ ⚠️ 행 인덱스 = 레벨, 1부터 빈 번호 없이 |
| `StageDataSet.csv` | 스테이지 · 맵 · 보스 키 | ✅ **6행 → 100행 확장 + `ExpPerHour`/`MesoPerHour` 지위 재정의** |
| **`StageMonsterDataSet.csv`** | 스테이지별 몬스터 스케일 (HP·공격력·Exp·Meso·아이템레벨) | 🔴 신규 — **온라인 사냥과 오프라인 정산의 공통 입력** |
| **`StageDropDataSet.csv`** | 드랍 테이블 통합 (몬스터/보스/오프라인/특수아이템) | 🔴 신규 |
| **`DungeonDataSet.csv`** | `DungeonType` × `DungeonStage` — 개방 조건 · 적 스케일 · 보상 · 입장권 | 🔴 신규 |
| `SkillDataSet.csv` | 스킬 50개 (Damage/Cooldown/MpCost 미사용 중) | ✅ Phase 2에서 실사용 |
| `ItemGearDataSet` / `GearEnhanceDataSet` / `GearOptionPoolDataSet` | 장비 · 스타포스 · 잠재/추가옵션 풀 | ✅ **새 장비 추가 = CSV 2행, 코드 0줄** |

> 원칙: **새 스테이지 추가 = CSV 행 + 맵 + 몬스터 `.model` 배치. 스크립트 0줄.** Phase 1의 성공 판정 기준이 정확히 이것.

---

## 8. Decided / deferred items

| Item | Status |
|---|---|
| 맵타입 = MapleTile(0), Body = `RigidbodyComponent` | **Decided** — 이미 구축·검증됨 |
| 보스 약화 = **플레이어 데미지 증가** (보스 HP 불변) | **Decided** (2026-08-12) |
| 스테이지·일반보스 = 싱글 / 특수 보스던전 = 멀티 | **Decided** (2026-08-12) — 멀티 구현은 M2 |
| 파티 시스템 | **Deferred → M2.** M1은 owner 단위 서명 seam만 유지 (§4-10) |
| 데이터 소유권 = CSV | **Decided** |
| **목표 스테이지 수 / 챕터 구조** | **Decided** (2026-08-12) — 초기 **10 챕터 × 서브 10 = 100 스테이지**, 이후 챕터 단위 확장 |
| **오프라인 보상 산식** | **Decided** (2026-08-12) — `분당 처치 수 × 몬스터 기대값 × (0.5 / 0.7)`, 몬스터 데이터에서 파생 (§4-6) |
| **던전 입장 제한 방식** | **Decided** (2026-08-12) — 던전별 **일일 무료 3회** + 추가 입장권(클리어 보상 / 구매), 2경로 독립 |
| **오프라인 맵 밀도 소스** | **Decided** (2026-08-12) — **A안: 런타임 자동 집계** (`StageFarmRateLogic`) |
| **리스폰 규칙** | **Decided** (2026-08-12) — 젠 위치 고정 · **7.5초** 주기 · 살아있으면 재젠 없음. 현재 `Monster.mlua` 구현이 이미 이 방식 |
| **실효율 계수 (이론 최대 대비 실제 사냥)** | **Deferred → Phase 0 T4.** 실측 캘리브레이션으로 확정 — 방치/사냥 밸런스 전체를 결정하는 값 |
| 던전 입장권을 던전별로 분리할지 공용 1종으로 둘지 | Deferred → Phase 4 |
| 일일 리셋 기준 시각 (서버 0시 / 접속 후 24h) | Deferred → Phase 4. 권장 = 서버 0시(`DateTimeLogic`) |
| **보스 처치 후 킬카운트 리셋 여부** | Deferred → Phase 3 |
| **오프라인 정산이 킬카운트를 쌓는가** | Deferred → Phase 3 (쌓으면 방치만으로 보스가 뚫림 — 신중) |
| 던전 인스턴싱 가능 여부 | Deferred → Phase 4-1 조사 결과로 확정 |
| 특수 보스던전 (자쿰·혼테일·핑크빈) | **Deferred → M2 Phase 5** — 싱글 자쿰 1종으로 패턴 확립 후 확장 |
| 월정액 결제 연동 | **Deferred → M2 Phase 6** (`PlayerSubscription:Activate` 호출부 1곳) |
| 상점 / 퀘스트 UI · 장비 세트효과 · 랭킹 | **Deferred → M2 Phase 6** |
| 추가 직업 (현재 Adele 1종) | Deferred — **코드는 이미 다직업 대응 완료**, `JobDataSet` 행 추가만 |
| `SfxLogic` 신설 | Deferred → Phase 4 착수 전 권장 (던전/보스 사운드 증가 직전) |
| `_ComponentName` 상수 / 상태명 상수 / `_UITheme` | Deferred — 해당 영역 작업 시 동반 처리 |
| `PlayerInventory` 분리 (62 메서드) | **Deferred — 사용자가 명시적으로 연기.** 임의 착수 금지 |
| 모바일 대응 | Deferred — `ui_lint L007`(버튼 88px 미만) 재검토 필요 |

---

## 9. Plan changes (revision log)

| When | Type | What changed | Reason | Impact |
|---|---|---|---|---|
| 2026-08-12 | Create | M1 GDD 신규 작성 (브라운필드) | 기존 워크스페이스(`project_status.md`)의 구현 위에 스테이지/방치/던전 설계를 얹음 | 신규 문서. 기존 구현 상태 변경 없음 |
| 2026-08-12 | Decide | 보스 약화 = 플레이어 데미지 증가 | `DamageCalcLogic` seam 재사용, `@Sync` 몬스터 HP 구조와 충돌 회피 | Phase 3-4 구현 방향 확정 |
| 2026-08-12 | Decide | 멀티 범위 = 특수 보스던전 한정, 파티는 M2 | 싱글 전제 유지 시 현 서버권위 구조를 그대로 사용 가능 | M1 전 구간 싱글. §4-10 seam 규약 추가 |
| 2026-08-12 | Decide | 스테이지 구조 = 10 챕터 × 서브 10 (100 스테이지), 이후 챕터 확장 | 곡선 재설계의 직접 입력값 | §2·§4-1 확정. Phase 0에 `StageDataSet` 6행→100행 확장 태스크 추가. **`StageIdBase` 상향 불필요**(서브 10 ≪ 999) |
| 2026-08-12 | **Modify** | **오프라인 보상 = 스테이지 시간당 수기 상수 → 몬스터 기대값 × 맵 밀도 파생값** | 사용자 산식 확정. 몬스터 밸런스를 바꾸면 방치 보상이 자동으로 따라와야 하고, 두 값을 손으로 맞추면 100 스테이지에서 반드시 어긋남 | ⚠️ **`StageDataSet.csv`의 `ExpPerHour`/`MesoPerHour` 컬럼이 파생값으로 성격 변경** — 제거 또는 오버라이드 격하 필요. `OfflineRewardLogic` 계산부 수정 대상. **기존 구현(24h 상한·미수령 누적·0.5/0.7·영구버프)은 전부 유지** — 바뀌는 건 "기본 방치 보상"을 얻는 경로뿐. Phase 0에 A/B안 결정 태스크 신설 |
| 2026-08-12 | Decide | 던전 입장 = 일일 무료 3회(카운터) + 추가 입장권(아이템), 2경로 독립 | 하나로 합치면 미사용분 처리·인벤 만실이 즉시 문제가 됨 | §4-8 확정. Phase 4에 `PlayerDungeonEntry` · 일일 리셋 · 입장권 아이템 태스크 추가 |
| 2026-08-12 | Add | 던전에도 `DungeonStage` 난이도 축 도입 (적 강화 + 지급량 증가) | 사용자 요구 | `DungeonDataSet.csv`가 2차원(`DungeonType` × `DungeonStage`)으로 확장. 본편 `StageMonsterDataSet` 스케일 축 재사용 |
| 2026-08-12 | Decide | 오프라인 맵 밀도 = **A안(런타임 자동 집계)**, 리스폰 = 젠 위치 고정 **7.5초** | 실제 배치와 어긋날 수 없음 + 이미 검증된 `BossPortalRegistryLogic` 패턴 재사용 | Phase 0을 T1~T7로 구체화. **코드 조사 결과 `Monster.mlua`가 이미 젠 위치 방식이라 새 스폰 시스템 불필요** — `RespawnDelay` 값 통일만. 집계 제외 3종(`IsPracticeTarget`/`IsBoss`/`RespawnOn=false`) 규칙 신설 |
| 2026-08-12 | Add | 실효율 캘리브레이션 태스크 (Phase 0 T4) | `N × 8`은 이론 최대치라, 그 50%가 실제 사냥 대비로는 50%를 넘을 수 있음 → "방치 < 사냥" 설계 의도가 깨질 위험 | Phase 0 T4에 실측 항목 추가. 결과값이 §8 Deferred의 "실효율 계수"로 확정됨 |
| 2026-08-12 | Resolve | `map/map0-0.map` = **안 쓰는 테스트 맵** (사용자 확인) | 드리프트 해소 | Phase 0 T7에서 `project_status.md`에 명시. 삭제 여부는 Phase 1 샘플 정리와 함께 판단 |
| 2026-08-13 | **Modify** | **레벨 곡선 `×1.05` 지수 → `727 × L²` 다항식** | 지수는 꼬리가 폭발해 "점점 오래"가 아니라 사실상 도달 불가가 된다. 계수 727은 "방치 50%로 100레벨 = 60일"을 만족하도록 역산 | `10BasicStatDataSet.csv` 200행 재생성. 누적 34,583,166 → 1,953,230,900. 기존 세이브의 누적 경험치는 **다른 레벨로 재해석**되므로 배포 전 데이터 초기화 필요 |
| 2026-08-13 | Decide | 난이도 곡선 확정 — 필드 `10+(S-1)+(c-1)`, 중간보스 `+4+(c-1)`, 챕터보스 `+5+2(c-1)` | 사용자 예시(1-1=10 … 1-10 필드19/보스24, 2-1=21)를 그대로 만족. **"보스 버프만으로 통과 방지"** 규칙이 10챕터 전부에서 성립 | `StageDataSet.csv`에 `Difficulty`/`BossDifficulty`/`RewardScale` 컬럼 추가, 100행 작성 |
| 2026-08-13 | **Modify** | **맵 규약: 4맵 순환 → 스테이지:맵 = 1:1** | 사용자 방침("맵은 추후 제작, 데이터로 먼저 만들고 나중에 연결") | Phase 1의 최대 설계 문제(**같은 맵을 공유해 몬스터 HP가 하나뿐**)가 **해소됨**. 데미지 배율 우회(안 A)도 인스턴스 맵(안 B)도 불필요. `StageFarmRateLogic`의 빈 `MapId` 경고 조건 수정(오버라이드 있으면 정상 상태) |
| 2026-08-13 | Decide | **사망 페널티** — 필드 사망 시 30분간 경험치·메소·아이템 드랍률 각 **−10%** / 보스 스테이지 사망은 **페널티 없이 필드 복귀** | 보스는 반복 도전이 전제(사냥으로 약화시켜 넘는 설계)라 실패 페널티가 그 구제책과 충돌 | Phase 1 T4. **`PlayerRateBonus`의 첫 생산자**가 되어 획득량 시스템 전체가 처음으로 실동작한다 |
