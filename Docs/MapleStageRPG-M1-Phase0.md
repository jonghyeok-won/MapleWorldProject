# 메이플 스테이지 RPG — Phase 0 상세 계획 "기준선 확보"

> 🔖 **AI note — resuming?** 새 세션에서 이어서 작업한다면 먼저 `msw-planning` 스킬을 로드하고 resume 플로우(`Archive/As-built.md` + GDD 읽기 → 상태 재구성)를 따르세요. 이 문서만 보고 바로 편집에 들어가지 마세요.
>
> 부모 문서: [MapleStageRPG-M1-GDD.md](MapleStageRPG-M1-GDD.md) · as-built 실상: 프로젝트 루트 `project_status.md`
>
> **이 Phase의 목표**: 이후 모든 작업이 딛고 설 **수치 기준선**을 만든다 — 스테이지 100개 골격, 오프라인 보상이 몬스터 데이터에서 자동으로 파생되는 구조, 그리고 신규 영속 컴포넌트가 안전하게 들어올 수 있는 저장 계층.

## Skills to reference (this Phase)

| 스킬 | 참조 문서 | 쓰이는 태스크 |
|---|---|---|
| `msw-general` | `references/platform.md` (필수), `references/workspace.md`, `references/entity.md`, `references/authoring.md` | 전체 |
| `msw-general` | `references/platform-maple.md` | T2, T5 (MapleTile) |
| `msw-general` | `references/dataset.md` | T3, T4 |
| `msw-general` | `references/model.md`, `references/monster.md` | T2 |
| `msw-scripting` | `references/verify-checklist.md` (매 구현 턴 필수) | 전체 |
| `msw-scripting` | `references/datastorage.md` | T6 |

## 이 Phase의 전제 (확정 사항)

| 항목 | 값 | 근거 |
|---|---|---|
| 스테이지 구조 | 10 챕터 × 서브 10 = **100 스테이지** | GDD §2 |
| 오프라인 맵 밀도 소스 | **A안 — 런타임 자동 집계** | 사용자 확정 2026-08-12 |
| 리스폰 규칙 | 젠 위치 고정, **7.5초** 주기, 그 위치의 몬스터가 살아있으면 재젠 없음 | 사용자 확정 2026-08-12 |
| 오프라인 지급 비율 | 일반 50% / 월정액 70% | 이미 구현·검증됨 |
| `map/map0-0.map` | **안 쓰는 테스트 맵** | 사용자 확인 2026-08-12 |

### 코드 조사로 확정된 사실 (2026-08-12, `Monster.mlua` 실측)

이 Phase의 설계가 딛고 있는 근거이므로 먼저 기록한다.

1. **현재 구현이 이미 "젠 위치" 방식이다.** `OnBeginPlay`에서 `SpawnPos = WorldPosition`을 기록하고, `Respawn()`이 그 좌표로 되돌린다. **엔티티 1개 = 젠 위치 1개**이고, 살아있는 동안 리스폰 타이머가 존재하지 않으므로 "살아있으면 재젠 안 됨"이 구조적으로 보장된다. → **새 스폰 시스템을 만들 필요가 없다.**
2. **재젠 간격 = `RespawnDelay` 단독.** `Dead()`가 `CorpseDuration`(시체 숨김)과 `RespawnDelay`(부활) **두 타이머를 동시에** 건다. 순차가 아니므로 합산되지 않는다.
   - ⚠️ 단 `CorpseDuration > RespawnDelay`이면 "부활 → 그 다음 숨김"이 되어 **살아있는데 안 보이는** 상태가 된다. 7.5 > 1.2라 현재는 안전하지만, `RespawnDelay`를 1.2초 밑으로 내리면 안 된다.
3. **집계에서 제외해야 하는 몬스터가 3종 있다** (T1 참고): `IsPracticeTarget=true`(안 죽음), `IsBoss=true`(1회성), `RespawnOn=false`(재젠 없음).

---

## Status checklist

> 상태: ⬜ 미착수 · 🟡 구현됨(미검증) · ✅ 검증 완료.
> 전부 ⬜로 시작. 구현 즉시 🟡, 검증 통과 후에만 ✅.

- ✅ **T1** 리스폰 주기 7.5초 통일 + 재젠 규칙 실측 검증 *(2026-08-12 완료, 실기 검증)*
- ✅ **T2** `StageFarmRateLogic` 신설 — 젠 위치 자동 집계 → 스테이지별 분당 기대값 *(2026-08-12 완료, 실기 검증)*
- ✅ **T3** `ExpPerHour` / `MesoPerHour` 지위 정리 (파생값 전환) *(2026-08-12 완료, 실기 검증)*
- 🟡 **T4** 스테이지 100개 골격 + 수급 곡선 설계 *(2026-08-13 구현·로드 검증 완료 / **실효율 캘리브레이션과 체감은 미검증** — 아래 참고)*
- ✅ **T5** 맵 이동 ↔ 스테이지 배선 (`PlayerStageProgress:EnterMap`) *(2026-08-12 완료, 실기 검증)*
- ✅ **T6** `PlayerDataRegistry` 도입 — `PlayerDBManager` 등록제 전환 *(2026-08-12 완료, 실기 검증)*
- ✅ **T7** 문서 정합 — `project_status.md` 갱신 *(2026-08-12 완료)*

**의존 순서**: `T1 → T2 → T3 → T4` (직렬). `T5`, `T6`, `T7`은 독립 — 병행 가능.
**T6은 Phase 3·4보다 먼저** 끝나야 한다 (신규 영속 컴포넌트 3종이 들어오기 전).

---

## Task detail

### T1 — 리스폰 주기 7.5초 통일 + 재젠 규칙 실측 검증

- **Goal**: 모든 일반 몬스터의 `RespawnDelay`가 7.5초이고, "죽은 자리에서만 / 살아있으면 재젠 없음"이 실제로 관측된다. T2의 산식(`× 8`)이 성립함을 확인한다.
- **필요 시스템·컴포넌트**: `Monster` (`@Component`) — **스크립트 수정 없음**. `.model`의 `RespawnDelay` 값만 변경.
  - 대상: `Models/Monsters/Snail.model`(현재 5초), 그 외 일반 몬스터 `.model` 전부.
  - **제외**: `TrainingDummy`(`IsPracticeTarget`), `GiantMushroom`(`IsBoss`, 테스트 보스).
- **데이터**: 없음 (`.model` 값).
- **UI**: 없음.
- **Done (검증) 기준**
  - AI 검증 가능: `refresh` → `logs(build)` 에러 0 → `play` → `[Monster] ... died, respawn in 7.5s` 로그 확인 → 7.5초 후 `[Monster] ... respawned at spawn point`.
  - AI 검증 가능: 몬스터를 죽이지 않고 방치했을 때 **추가 스폰 로그가 없음**(살아있으면 재젠 안 됨).
  - AI 검증 가능: 죽인 위치와 다른 곳으로 밀어낸 뒤 죽여도 **원래 좌표로 복귀**하는지 (`SpawnPos` 동작).
  - ⚠️ **`CorpseDuration`(1.2초) < `RespawnDelay`(7.5초)** 관계가 유지되는지 확인. 뒤집히면 살아있는데 안 보이는 버그.
- **의존**: 없음 (Phase 0의 첫 태스크).
- **Skills (예측)**: `msw-general` → `references/model.md`, `references/monster.md` / `msw-scripting` → `references/verify-checklist.md`
- **⚠️ 주의**: `.model`은 반드시 **ModelBuilder 경유**. 직접 JSON 편집 금지.

#### ✅ T1 완료 기록 (2026-08-12)

**변경한 것**
| 대상 | 변경 |
|---|---|
| `RootDesk/MyDesk/Models/Monsters/Snail.model` | `script.Monster.RespawnDelay` 5 → **7.5** (`ModelBuilder`, typeKey `double`) |
| `map/map01.map` → `Snail01` | 같은 필드 5 → **7.5** (`MapBuilder.patchComponent`) |

**🔴 이 태스크에서 발견한 가장 중요한 사실 — `.model`만 고치면 안 된다**
`placeModel`이 모델의 `Values`를 맵 인스턴스의 `@components`로 **미러링**하므로, 배치된 엔티티는 자기 사본을 들고 있고 **런타임에는 인스턴스 값이 이긴다.**
→ 앞으로 몬스터 수치(HP·Exp·Meso·드랍·리스폰)를 바꿀 때는 **모델 + 배치된 맵 인스턴스 양쪽**을 패치해야 한다. T2가 읽는 값도 인스턴스 값이다.

**검증 증거 (실기, `play` → `logs(normal)`)**
```
[T1] BEFORE name=Snail01 Hp=500.0/500.0 RespawnDelay=7.5 CorpseDuration=1.2 IsDead=false
[T1] KILL at t=24.29
[Monster] Snail01 died, respawn in 7.5s              (15:15:23)
[Monster] Snail01 respawned at spawn point           (15:15:30)  ← 약 7초 후
[T1] AFTER t=54.30 IsDead=false Hp=500.0/500.0 pos=(12.07,-3.02) spawnPos=(12.00,-2.60) backAtSpawn=true
[T1] FINAL t=69.47 IsDead=false Hp=500.0/500.0 RespawnDelay=7.5
```
- ✅ 런타임 `RespawnDelay` = 7.5
- ✅ 사망 → 7.5초 후 리스폰, **원래 젠 위치로 복귀**
- ✅ **살아있는 동안 재젠 없음** — `[Monster] Snail01 spawned` 로그가 최초 1회뿐이고, 45초 이상 생존 구간에 추가 스폰 로그 0건
- ✅ 불변조건 `CorpseDuration(1.2) < RespawnDelay(7.5)` 유지
- ✅ `logs(build)` 에러 0 (`LIA 1113/1114/1115` Info, `LWA 4012 UIMode` Warning은 전부 기존 항목)
- 🟢 `[LWA-3019] Snail01/StateComponent Legacy` 경고는 `project_status.md` §7에 기록된 **기존 무해 경고** (Pattern A 정상)

**제외한 대상 (의도적)**
`TrainingDummy`(`IsPracticeTarget=true`, 죽지 않음) / `GiantMushroom`(`IsBoss=true`, 1회성) — 둘 다 지속 수급원이 아니므로 리스폰 주기 통일 대상이 아니고, T2 집계에서도 제외된다.

---

### T2 — `StageFarmRateLogic` 신설 (젠 위치 자동 집계)

- **Goal**: 월드 부팅 시 각 맵의 유효 젠 위치를 세어, **스테이지별 분당 기대 수급(메소·경험치·아이템 롤 횟수)** 을 산출해 보관한다. 오프라인 정산이 이 값을 읽는다.
- **산식**
  ```
  젠 위치 수 N     = 해당 맵의 유효 Monster 엔티티 수
  분당 처치 수     = N × (60 / RespawnDelay)      -- 7.5초 → N × 8
  분당 메소        = 분당 처치 수 × MesoReward
  분당 경험치      = 분당 처치 수 × ExpReward
  분당 아이템 롤   = 분당 처치 수 회 × DropItemChance
  ```
- **필요 시스템·컴포넌트**: **`StageFarmRateLogic`** (`@Logic`, 신규) — `RootDesk/MyDesk/Stage/`.
  - **패턴은 `BossPortalRegistryLogic`을 그대로 따른다**: "Static Room의 모든 맵 엔티티는 플레이어 접속 **이전에** 전부 `OnBeginPlay` 완료"라는 이미 검증된 특성 위에 성립 (`project_status.md` §8 "월드 부팅 순서").
  - 조회 API: `GetPerMinuteRate(stageId) -> {meso, exp, itemRolls}`
- **🔴 집계에서 제외할 것 3종** (빠뜨리면 방치 보상이 부풀려짐)
  | 제외 대상 | 이유 |
  |---|---|
  | `IsPracticeTarget = true` | 죽지 않음 → 수급 0인데 세면 훈련용 더미가 방치 보상을 만들어냄 |
  | `IsBoss = true` | 1회성 처치. 반복 수급이 아님 |
  | `RespawnOn = false` | 죽으면 `Destroy()` — 지속 수급원이 아님 |
- **🔴 스테이지 : 맵이 1:1이 아니다** (이 태스크의 최대 난점)
  - `StageDataSet.csv`의 2-1·2-2는 **`MapId`가 비어 있고**, 100 스테이지에 맵 100개를 만들 수도 없다.
  - → 집계는 **맵 단위**로 하고, **스테이지별 배율을 곱해** 스테이지 값을 낸다:
    `스테이지 수급 = 그 맵의 집계값 × 스테이지 스케일 배율`
  - **Phase 0 범위**: 맵 집계 + "배율을 곱하는 자리(seam)"까지. **실제 배율 테이블(`StageMonsterDataSet`)은 Phase 1**이며, Phase 0에서는 배율 = 1.0 pass-through로 둔다.
  - ⚠️ 이 seam이 없으면 Phase 1에서 이 Logic을 다시 뜯어야 한다. **`DamageCalcLogic`/`RewardCalcLogic`이 쓴 것과 같은 seam 패턴**으로 처음부터 넣을 것.
  - ⚠️ `MapId`가 비어 있는 스테이지는 **집계 불가** → `log_warning` + 0 반환. 조용한 폴백 금지(`project_status.md` §8).
- **데이터**: 읽기 전용으로 `Monster` 컴포넌트 프로퍼티(`MesoReward`/`ExpReward`/`DropItemChance`/`RespawnDelay`), `StageDataSet.csv`의 `MapId`.
- **UI**: 없음.
- **Done (검증) 기준**
  - AI 검증 가능: 부팅 로그에 스테이지별 집계 결과 1줄씩 (`[StageFarmRate] 1-1 map01 spawns=N perMin meso=... exp=...`).
  - AI 검증 가능: **손으로 센 map01의 몬스터 수와 로그의 `spawns=N`이 일치**.
  - AI 검증 가능: 훈련용 더미/테스트 보스가 있는 맵에서 그 둘이 `N`에 **포함되지 않음**.
  - AI 검증 가능: `MapId` 빈 스테이지(2-1/2-2)에서 `log_warning` 발생 + 0 반환.
- **의존**: **T1** (`RespawnDelay`가 확정돼야 산식이 맞음).
- **Skills (예측)**: `msw-scripting` (`@Logic` 작성 + `references/verify-checklist.md`) / `msw-general` → `references/workspace.md`(부팅 순서), `references/entity.md`

#### ✅ T2 완료 기록 (2026-08-12)

**선행 처리 — 몬스터 배치 (사용자 지시: 스테이지당 30개)**

착수 시점에 유효 젠 위치가 map01에 1개뿐이라 집계할 대상이 없었다. 사용자 결정에 따라 **map01~map04에 각 30개**를 배치했다.

| 맵 | 배치 | 발판 분석 |
|---|---|---|
| map01 | `Snail_01`~`Snail_30` | 연속 지면 1개 (y=-3.02, x −52.15~64.75) |
| map02 | 〃 | 걸을 수 있는 구간 8개 (높이 6단) → 길이 비례 분산 |
| map03 | 〃 | 구간 5개 → 길이 비례 분산 |
| map04 | 〃 | 연속 지면 1개 (y=-0.02, x −9.85~12.55) |

- 배치 규칙: 걸을 수 있는(`attribute.walk == 1`) 수평 발판을 (y, layer)별로 병합 → 길이 비례로 30개를 나눠 균등 배치 → **발판 Y + 0.4**(`monster.md` §9, 중력으로 깔끔히 착지) → 발판 끝에서 **0.6 여유**(`PredictFootholdEnd` 반전 여지).
- ⚠️ **`map01/Snail01`(기존 1마리)은 제거**했다. 인스턴스에서 `MesoReward`가 `1000`으로 덮여 있어 혼자만 수치가 달랐고, 30개가 서로 다른 값을 가지면 집계 검증이 무의미해진다. 30개 전부 모델 기준값(메소 30)으로 통일 — **실제 수치는 T4에서 재산출**(사용자 결정 2026-08-12).
- 📌 **`project_status.md`의 "map04 발판 0개 → 낙하"는 stale.** 실측 결과 발판 **42개**가 있고 정상 배치·착지했다 (→ T7에서 정정).

**만든 것**: `RootDesk/MyDesk/Stage/StageFarmRateLogic.mlua` (`@Logic`, 신규)

| API | 역할 |
|---|---|
| `GetPerMinuteRate(stageId)` | `{SpawnCount, KillsPerMin, Meso, Exp, Items}` — nil 반환 없음 |
| `GetMesoPerMinute` / `GetExpPerMinute` / `GetSpawnCount` | 편의 접근자 |
| `Rebuild()` | 캐시 폐기 (런타임 스폰/제거 후 호출) |
| `ApplyStageScale(stageId, kind, value)` | **스테이지 배율 seam** — 현재 pass-through, Phase 1의 `StageMonsterDataSet`이 채운다 |

**설계 판단 3가지**
| 항목 | 결정 | 이유 |
|---|---|---|
| 집계 시점 | **최초 요청 시 지연 계산 + 캐시** (`OnBeginPlay` 아님) | `@Logic`의 `OnBeginPlay`는 맵 엔티티 완료와 **순서가 보장되지 않는다**. 너무 일찍 세면 조용히 0이 된다. 실제 소비처(로그인 시 오프라인 정산)는 부팅 한참 뒤라 지연이 항상 안전 |
| 젠 주기 | **몬스터마다 자기 `RespawnDelay` 사용** | 맵에 빠른 몬스터와 느린 몬스터가 섞여도 합산이 맞는다. 30이든 7.5초든 **어디에도 하드코딩 없음** |
| 스테이지 배율 | 지금 seam만, 테이블은 Phase 1 | 맵 1개가 여러 스테이지를 뒷받침해야 하므로 곱하는 자리가 먼저 필요. 나중에 넣으면 이 Logic을 다시 뜯어야 함 |

**검증 증거 (실기)**
```
[T2-SUMMARY] 1-1(spawn=30 kpm=240 meso=7200 exp=1200)  1-2(spawn=30 kpm=240 meso=7200 exp=1200)
             1-3(spawn=30 kpm=240 meso=7200 exp=1200)  1-4(spawn=30 kpm=240 meso=7200 exp=1200)
             2-1(spawn=0 kpm=0 meso=0 exp=0)  2-2(spawn=0 kpm=0 meso=0 exp=0)
[T2-EXCLUDE] map01 raw=31 practiceTarget=1 boss=0 -> counted should be 30
[T2-BOSSMAP] BossMap01 raw script.Monster = 1 (all IsBoss, must not be counted anywhere)
```
- ✅ **맵에서 세어 온 값** — `spawn=30`이 4개 스테이지 전부에서 실제 배치 수와 일치
- ✅ 산식 일치 — `240 = 30 × (60/7.5)`, `7200 = 240 × 30`, `1200 = 240 × 5`
- ✅ **훈련용 더미 제외 확인** — map01 원시 31개 중 `IsPracticeTarget` 1개를 빼고 30개만 집계
- ✅ 보스 제외 확인 — `BossMap01`의 `IsBoss` 몬스터는 어느 스테이지에도 안 잡힘
- ✅ `MapId` 없는 2-1/2-2는 **0 + `log_warning`** (조용한 폴백 금지 원칙)
- ✅ `logs(build)` 에러 0 (신규 항목 없음)
- 🟢 `[LWA-3019] Snail_NN/StateComponent Legacy` 경고 30건은 기존 무해 경고가 인스턴스 수만큼 늘어난 것 (Pattern A 정상, `project_status.md` §7)

> ⚠️ **아직 오프라인 보상의 실제 수치는 바뀌지 않았다.** `OfflineRewardLogic`은 여전히 `ExpPerHour`/`MesoPerHour`를 읽는다 — 배선은 **T3**에서 한다.

---

### T3 — `ExpPerHour` / `MesoPerHour` 지위 정리

- **Goal**: 수급 값의 **소유자가 하나**가 된다. 수기 상수와 파생값이 공존하는 상태를 없앤다.
- **결정할 것**: 두 컬럼을 ① 제거 ② "0이면 자동, 값이 있으면 수동 오버라이드"로 격하 — 둘 중 하나.
  - **권장 = ②**. 특정 스테이지만 손으로 튜닝할 여지를 남기면서 기본은 자동. 단 **"둘 다 유효한 소유자"가 되지 않도록** 우선순위를 코드 주석과 CSV 헤더에 명시할 것.
- **필요 시스템·컴포넌트**: `StageData` (`@Struct`), `StageDataLogic` (`@Logic`), `OfflineRewardLogic` (`@Logic`) — 계산부가 `StageFarmRateLogic`을 읽도록 전환.
- **데이터**: `StageDataSet.csv` 헤더 변경 가능성 → `.userdataset` 메타도 함께.
- **Done (검증) 기준**
  - AI 검증 가능: 오프라인 정산 로그의 메소/경험치가 **T2 집계값 × 경과분 × 0.5** 와 일치.
  - AI 검증 가능: 기존 회귀 없음 — 24h 구간 상한 · 미수령 누적 · `isOffline=true`(영구 버프만) 3가지가 이전과 동일하게 동작.
  - ⚠️ **기존 검증된 동작을 깨뜨리지 말 것.** 바뀌는 것은 "기본 방치 보상을 어디서 얻는가" 한 곳뿐이다.
- **의존**: **T2**.
- **Skills (예측)**: `msw-general` → `references/dataset.md` / `msw-scripting` → `references/verify-checklist.md`

#### ✅ T3 완료 기록 (2026-08-12)

**채택안: ② 오버라이드로 격하** — `ExpPerHour`/`MesoPerHour`는 이제 **선택적 오버라이드**다. `0`(정상) = 맵에서 집계, `>0` = 손으로 고정.

| 파일 | 변경 |
|---|---|
| `Stage/StageFarmRateLogic.mlua` | `GetEffectivePerMinute(stageId)` 신설 — **오버라이드 vs 집계를 결정하는 유일한 지점**. `ExpSource`/`MesoSource`로 어느 쪽이 값을 만들었는지 반환 (+ `GetEffectiveExpPerMinute`/`GetEffectiveMesoPerMinute`) |
| `Stage/StageData.mlua` | 두 필드의 의미를 주석으로 재정의 + **"직접 읽지 말고 `GetEffectivePerMinute`을 거쳐라"** 명시 |
| `Offline/OfflineRewardLogic.mlua` | 정산 기준값을 `stageData.ExpPerHour * hours` → `_StageFarmRateLogic:GetEffectivePerMinute(...)` 로 교체. 로그에 기준값·소스·젠 개수 추가 |
| `Stage/StageDataSet.csv` | 1-1~1-4 → `0,0`(집계). 2-1/2-2는 맵이 없어 **오버라이드 유지**(480/12500, 650/17000) |

**설계 판단**
- **소스를 kind별로 기록** (`ExpSource` / `MesoSource` 각각) — "메소만 고정하고 경험치는 맵을 따르게" 가 정당한 저작 상태인데, 플래그가 하나면 그 상태가 숨는다.
- **오버라이드 판정을 한 곳에만** — 두 소유자가 공존하면 안 되므로, 어느 분기를 타든 값을 만든 주체는 하나이고 소스 문자열이 그것을 증언한다.
- **로그에 소스를 찍는다** — 지급액이 이상할 때 "맵을 볼지 CSV를 볼지"를 로그 한 단어가 알려준다.

**🟡 부수적으로 고친 것 — 부동소수점 절삭 1 손실**
`elapsed / 60`을 먼저 계산하면 분(minute)이 이진수로 순환소수가 되어, 수학적으로 정수여야 할 금액이 미세하게 아래로 떨어지고 `math.floor`가 1을 깎았다. **262초 @1200/분이 2620이 아니라 2619**를 지급.
→ **60으로 나누는 것을 마지막에** (`perMin * elapsed * rate / 60`). 기존 코드에도 있던 결함이며 회귀가 아니다.

**검증 증거 (실기)**
```
[T3] 1-1 csv(exp=0 meso=0)      spawns=30 -> exp/min=1200.0(counted)  meso/min=7200.0(counted)  => /h exp=72000 meso=432000
[T3] 1-4 csv(exp=0 meso=0)      spawns=30 -> exp/min=1200.0(counted)  meso/min=7200.0(counted)  => /h exp=72000 meso=432000
[T3] 2-1 csv(exp=480 meso=12500) spawns=0 -> exp/min=8.0(override)    meso/min=208.3(override)  => /h exp=480 meso=12500
[T3] 2-2 csv(exp=650 meso=17000) spawns=0 -> exp/min=10.8(override)   meso/min=283.3(override)  => /h exp=650 meso=17000

[OfflineReward] ... away 262s at stage 1-1 (free, x0.50) base/min exp=1200.0(counted) meso=7200.0(counted) spawns=30 -> exp=2619 meso=15719
  (FP 수정 후)
[T3-MATH] elapsed=262s    capped=262s   | exact exp=5240.0    | free(x0.5)=2620   sub(x0.7)=3668    mesoFree=15720
[T3-MATH] elapsed=86400s  capped=86400s | exact exp=1728000.0 | free(x0.5)=864000 sub(x0.7)=1209600 mesoFree=5184000
[T3-MATH] elapsed=200000s capped=86400s | ... (동일)   ← 24h 상한 유지
```
- ✅ 집계 경로 — 1-1~1-4가 CSV 0에서 집계값(1200/7200 per min)으로 해석, 소스 `counted`
- ✅ 오버라이드 경로 — 2-1/2-2가 CSV 값을 그대로 왕복(480→8.0/min→480/h), 소스 `override`
- ✅ **오프라인 정산이 실제로 이 값을 씀** — `[OfflineReward]`에 `base/min exp=1200.0(counted) spawns=30`
- ✅ 24h 상한 유지 (200,000초 → 86,400초로 클램프)
- ✅ 월정액 0.7 / 일반 0.5 비율 유지
- ✅ FP 절삭 해소 (2619 → 2620, 15719 → 15720)
- ✅ `logs(build)` 에러 0, 런타임 Error 0

**🔴 T4로 넘기는 것 — 지금 수치는 의도적으로 안 맞다**
1-1이 **시간당 메소 432,000 / 경험치 72,000**이 됐다(기존 CSV는 3,000 / 100). 배선이 목적이었고 균형은 T4 몫이다.
또한 **1-4(432,000/h) > 2-1(12,500/h)** 로 진행 역전이 생겼다 — 2-1/2-2는 아직 맵이 없어 오버라이드 값이 남아 있기 때문. T4에서 100 스테이지 곡선을 깔면서 함께 해소한다.

---

### T4 — 스테이지 100개 골격 + 수급 곡선 설계

- **Goal**: `StageDataSet.csv`가 `1-1`~`10-10` 100행이 되고, 200레벨 도달까지의 성장 속도가 의도한 곡선을 그린다.
- **설계 입력**
  - 목표: 레벨 200 누적 경험치 **34,583,166** (`10BasicStatDataSet.csv`, 레벨당 ×1.05).
  - 공급: T2가 산출하는 스테이지별 분당 경험치 × 방치 비율(0.5/0.7) + 실제 사냥.
  - 구조: 챕터 = 보스 단위. **서브 5 = 중간보스, 서브 10 = 챕터 보스 = 다음 챕터 게이트**.
- **🔴 캘리브레이션이 필요한 이유** (이 태스크의 핵심 리스크)
  - T2의 `N × 8`은 **"젠되자마자 즉시 처치"를 가정한 이론 최대치**다. 실제 플레이어는 이동·타겟팅 때문에 여기에 못 미친다.
  - 방치 보상이 이론 최대의 50%라면, **실제 사냥 대비로는 50%보다 높을 수 있다** — 그러면 "방치가 사냥보다 유리"라는 설계 의도 위반이 된다.
  - → **실측 캘리브레이션 필수**: 같은 스테이지에서 1분 실제 사냥 처치 수를 측정해 이론 최대 대비 실효율을 구하고, 그 값을 곡선 설계에 반영한다. 필요하면 0.5/0.7 비율이 아니라 **집계 단계에 실효율 계수**를 넣는다.
- **데이터**: `StageDataSet.csv` (100행) + `.userdataset`.
- **Done (검증) 기준**
  - AI 검증 가능: 로드 성공 (100행), `StageDataLogic`의 `MapId` 인덱스 정상, `_StageLogic:Format`이 `10-10`을 올바로 되돌림.
  - AI 검증 가능: 스테이지별 분당 기대값이 챕터가 오를수록 **단조 증가**.
  - AI 검증 가능: 1-1부터 200레벨까지 누적 소요 시간의 산술 추정이 의도한 범위 안.
  - ⚠️ **needs user test**: "강해지는 게 체감되는가"는 AI가 판정할 수 없음. 사용자가 실제로 몇 스테이지 플레이해 보고 속도를 평가해야 함.
- **의존**: **T3** (수급 소유자가 정리된 후).
- **Skills (예측)**: `msw-general` → `references/dataset.md`
- **⚠️ 함정**: `10BasicStatDataSet.csv`의 로더는 `level ~= i`(행 인덱스 불일치)면 **로드를 통째로 실패**시킨다. 레벨 CSV를 건드릴 일이 생기면 1부터 빈 번호 없이 순서대로.

#### 🟡 T4 진행 기록 (2026-08-13)

**사용자 확정 설계 의도**
1. 방치만으로 **100레벨 = 2개월**, 이후 계속 느려짐. 요구 경험치는 **`y = x²` 형태**.
2. 열심히 하는 유저의 배수는 **정하지 않음** (유료 재화 등 변수가 많음) → 설계 기준선은 **방치 50%** 하나로 잡음.
3. 난이도: 미니 스테이지 **아주 소폭**, 중간보스 **소폭**, 보스 **어느 정도** 상승. 필드몹이 그보다 강해지면 안 됨.
   사냥을 오래하면 보스만 약해져 넘어갈 수 있되, **너무 약한 캐릭터가 보스 버프만으로 통과하는 것은 방지** — 다음 스테이지 난이도가 *이전 필드*와 *보스* 사이에 오도록.

**난이도 공식 (지정하신 예시를 그대로 만족)**
```
필드 D(S) = 10 + (S-1) + (챕터-1)      -- 스테이지마다 +1, 챕터 전환 시 +1 추가
중간보스(서브5)  = D + (4 + 챕터-1)
챕터보스(서브10) = D + (5 + 2×(챕터-1))
```
| | 1-1 | 1-4 | 1-5 | 1-10 | 2-1 |
|---|---|---|---|---|---|
| 필드 | 10 | 13 | 14 | 19 | **21** |
| 보스 | — | — | **18** | **24** | — |

- ✅ **"보스 버프만으로 통과" 방지 규칙이 전 챕터에서 성립**: `이전 필드 < 다음 챕터 첫 필드 < 이전 보스` (1장 `19 < 21 < 24`, 9장 `107 < 109 < 128`). 보스를 겨우 넘긴 캐릭터도 다음 필드에서 다시 한 단계 벽을 만난다.
- 보스/필드 비율은 1.12~1.29로 유지 — 누적 킬 약화(Phase 3)로 넘길 수 있는 범위.

**레벨 곡선**: `MaxExp[L] = 727 × L²` (200행 재생성)
- `727`은 임의값이 아니라 **"방치 50%로 100레벨 = 60일"을 만족하도록 역산**한 계수다. 몬스터 경험치를 읽기 쉬운 값(1-1에서 5)으로 **고정**하고 계수를 푼 것 — 반대로 풀면 몬스터 경험치가 1로 반올림돼 100개 스테이지가 정수 12개를 나눠 쓰게 된다.
- ⚠️ **기존 `×1.05` 지수 곡선에서 다항식으로 교체**했다. 지수 곡선은 꼬리가 폭발해 "점점 오래"가 아니라 "사실상 불가능"이 된다.
- 보상이 난이도에 **선형**으로 붙고 요구치가 **제곱**이므로, **레벨당 소요 시간이 선형으로 증가**한다 — 이것이 "초반 쉽고 점점 오래"의 실제 구현.

| 레벨 | 10 | 50 | 100 | 150 | 200 |
|---|---|---|---|---|---|
| 누적 도달(방치) | 0.2일 | 12일 | **60일** | 145일 | 268일 |
| 그 레벨 1개에 걸리는 시간 | 0.06일 | 0.58일 | 1.34일 | 2.08일 | 2.85일 |

**100 스테이지 : 4 맵 문제**
맵은 4개뿐인데 스테이지는 100개다. → `StageDataSet.csv`에 **`Difficulty` / `BossDifficulty` / `RewardScale`** 컬럼을 추가하고, 스테이지는 4개 맵을 **순환 사용**한다. 같은 맵에서 같은 몬스터를 잡아도 **스테이지가 그 킬의 가치를 결정**한다 — T2에서 미리 만들어 둔 `ApplyStageScale` seam이 정확히 이 자리다.

**변경 파일**
| 파일 | 변경 |
|---|---|
| `Inventory/Core/Data/DataSet/10BasicStatDataSet.csv` | 200행 재생성 (`727 × L²`). BOM 유지, `Level`=행 인덱스 유지 |
| `Stage/StageDataSet.csv` | 6행 → **100행**, 컬럼 3개 추가, MapId 4개 순환 |
| `Stage/StageData.mlua` | 새 컬럼 파싱 + `HasBoss()`. `RewardScale`은 **0/파싱실패 시 1.0 폴백**(0이면 그 스테이지가 조용히 무보상이 된다) |
| `Stage/StageFarmRateLogic.mlua` | `ApplyStageScale`이 pass-through → `RewardScale` 실제 적용 |

**검증 증거 (실기)**
```
[StageDataLogic] loaded 100 stage(s), highest authored = 10-10
[T4] 1-1   달팽이 숲 1     map=map01 D=10  boss=0   scale=1.00  | spawns=30 exp/min=1200  meso/min=7200
[T4] 1-5   달팽이 숲 중간보스 map=map01 D=14  boss=18  scale=1.40  | exp/min=1680
[T4] 1-10  달팽이 숲 보스   map=map02 D=19  boss=24  scale=1.90  | exp/min=2280
[T4] 2-1   서리 평원 1     map=map03 D=21  boss=0   scale=2.10  | exp/min=2520
[T4] 10-10 시간의 균열 보스  map=map04 D=118 boss=141 scale=11.80 | exp/min=14160
[T4] levelRows=200  MaxExp[1]=727 MaxExp[100]=7270000 MaxExp[200]=29080000
```
- ✅ 100행 로드, `10-10`까지 정상 (`StageIdBase` 상향 불필요 확인)
- ✅ **새 컬럼 3개가 실제로 읽힌다** — `.userdataset` 수정 없이 CSV 헤더만으로 인식됨
- ✅ **`RewardScale`이 실제로 곱해진다** — `1200 × 11.80 = 14160` 정확히 일치. 4개 맵으로 100개 스테이지가 서로 다른 가치를 갖는 것이 확인됨
- ✅ 레벨 CSV 200행 로드 (`level ~= i` 실패 없음)
- ✅ 빌드 에러 0 / 런타임 Error 0

**🟡 아직 검증 못 한 것 (정직하게)**
1. **실효율 캘리브레이션** — `젠 위치 × 8`은 "젠되자마자 즉시 처치"를 가정한 **이론 최대치**다. 실제 사냥 효율을 재지 않았으므로, 방치 50%가 실제 사냥 대비 몇 %인지는 여전히 모른다. **사람이 1분간 실제로 사냥해 처치 수를 세야 한다.**
2. **체감 성장 속도** — "60일"은 산술 모델값이다. 재미있는지는 AI가 판정할 수 없다.
3. **스테이지↔레벨 대응 가정** — 모델은 "레벨 L에서 스테이지 `floor(L/2)`를 사냥한다"(200레벨:100스테이지)를 **가정**했다. 실제 진행 게이팅(보스 못 뚫으면 정체)은 Phase 1의 몬스터 HP 스케일이 정해지기 전엔 확정할 수 없다.
4. **메소 곡선** — 현재 경험치와 같은 배율(11.8배)이다. 강화 비용 싱크가 생기는 Phase 2에서 메소만 더 가파르게 갈 필요가 생길 수 있고, 그때는 `ApplyStageScale`의 `kind` 분기만 열면 된다.

---

### T5 — 맵 이동 ↔ 스테이지 배선

- **Goal**: 포탈로 맵을 옮기면 `PlayerStageProgress.MaxStageId`가 실제로 갱신된다. (현재 호출부 0개라 **전원 1-1 고정**)
- **필요 시스템·컴포넌트**: `PortalGate` (`@Component`) 의 텔레포트 성공 지점 → `PlayerStageProgress:EnterMap(mapId)`.
  - `StageDataLogic:GetStageIdByMapId`는 **이미 준비돼 있음**.
  - `EnterMap`은 **더 앞선 스테이지일 때만** 최댓값을 올린다(되돌아가도 수입이 안 줄어듦) — 이미 구현된 동작.
- **데이터**: `StageDataSet.csv`의 `MapId` 컬럼.
- **Done (검증) 기준**
  - AI 검증 가능: map01 → map02 이동 후 `MaxStageId`가 1002로 갱신되는 로그.
  - AI 검증 가능: map02 → map01로 **되돌아가도 `MaxStageId`가 1002 유지**.
  - AI 검증 가능: 이동 → `stop`/`play` 재로그인 후에도 DB에서 복원됨.
- **의존**: 없음 (독립, 병행 가능).
- **Skills (예측)**: `msw-scripting` → `references/verify-checklist.md` / `msw-general` → `references/platform-maple.md`

#### ✅ T5 완료 기록 (2026-08-12)

**계획과 다르게 간 곳 — 포탈이 아니라 플레이어의 `OnMapEnter`에 달았다.**

계획서는 "포탈 이동 지점에서 호출"이었으나, `PlayerStageProgress`에 `OnMapEnter(Entity)` 훅을 추가했다 (`Stage/PlayerStageProgress.mlua`).

| | 포탈에 달기 | `OnMapEnter`에 달기 (채택) |
|---|---|---|
| 포탈 이동 | O | O |
| 부활 / GM 이동 / 향후 던전 입장 | **누락** — 각각 호출부를 추가해야 함 | O (구조적으로 전부 포함) |
| 실패 양상 | 호출부 목록이 조용히 낡음 | 없음 |

- `@ExecSpace("ServerOnly")` 필수 — 클라이언트에서는 `OnMapEnter`가 **이미 그 맵에 있던 다른 플레이어에 대해서도** 발화하므로, 남의 입장이 내 컴포넌트에 기록될 수 있다.
- DB 로드 순서와 무관하게 안전: 로드 전에 실행되면 로드가 덮어쓰고, 로드 후에 실행되면 `EnterStage`가 최댓값만 올린다.

**검증 증거 (실기, 서버에서 실제 맵 이동)**
```
[T5] BEFORE map=map01 Max=1-1 Cur=1-1
[PlayerStage] ... reached a new best stage: 1-2
[T5] -> map02 : map=map02 Max=1-2 Cur=1-2
[PlayerStage] ... reached a new best stage: 1-3
[T5] -> map03 : map=map03 Max=1-3 Cur=1-3
[T5] -> map01 : map=map01 Max=1-3 Cur=1-1     ← 되돌아가도 Max 유지
[T5] FINAL map=map01 Max=1-3 Cur=1-1
```
- ✅ 맵 이동이 스테이지 진행도를 실제로 갱신 (전원 1-1 고정 해소)
- ✅ **되돌아가도 `MaxStageId`가 안 내려감** — 오프라인 수입이 줄지 않는다는 설계 의도 확인
- ✅ `CurrentStageId`는 실제 맵을 따라감 (1-1로 복귀)

---

#### ✅ T6 완료 기록 (2026-08-12)

**바뀐 것**: `PlayerDBManager`의 **4개 블록에 흩어져 있던 컴포넌트 이름 나열 → 목록 1곳**.

| 항목 | 전 | 후 |
|---|---|---|
| 컴포넌트 이름이 적힌 곳 | Load / OnLoaded / Save / OnSaved **4곳** | `GetRequiredComponentNames()` + `GetOptionalComponentNames()` **2곳(=1 레지스트리)** |
| 새 영속 컴포넌트 추가 비용 | 4곳 수정, 하나 빠뜨리면 **조용히 유실** | 목록에 이름 1줄 |
| 필수 컴포넌트 누락 시 | nil 역참조로 로드 전체 사망 | `MissingRequiredCount` 기록 + `log_error` + **로드 중단(저장 비활성 유지)** |

- 네 단계 전부 `ResolvePersistentComponents()` 하나만 호출하므로, **"Load엔 넣고 Save엔 빠뜨리는" 버그를 표현할 수 없게 됐다** — `PlayerStat`이 매 세션 초기화되던 사고의 근본 원인.
- **순서 보존** — 배열로 유지. `PlayerJob`이 먼저 복원돼야 활성 직업을 읽는 컴포넌트들이 성립한다.
- 필수/선택의 실패 양상을 의도적으로 다르게 뒀다: 필수 누락은 **로드 중단**(도메인 없이 로드한 뒤 저장하면 기본값이 실데이터를 덮음), 선택 누락은 경고 1회 후 건너뜀(`Global/DefaultPlayer.model`은 손으로 부착해야 하므로 정당한 부재).
- 기존 보호장치 전부 보존: `contributedKeys` 지역 테이블, `OnSavedToDB` 미확인 키 재시도, 300초 주기, 빈 저장 스킵, 로드 재시도 3회.

> 📌 **완전 자기등록(self-registration)은 하지 않았다.** 컴포넌트가 스스로 레지스트리에 등록하는 방식이 "구조적으로 불가능"에 더 가깝지만, `OnBeginPlay` 순서 의존이 새로 생긴다. 실제 사고 원인이었던 "4곳 중 3곳만 수정"은 목록 1곳으로 이미 제거되므로, 동작하는 저장 코드에 순서 리스크를 새로 들이지 않는 쪽을 택했다.

**검증 증거 (실기, `stop` → `play` 재로그인 왕복)**
```
[T6] resolved=9 components, missingRequired=0, IsLoadSuccess=true
(재시작 후)
[PlayerDBManager] player data loaded
[T6-RELOAD] loadOk=true resolved=9 missingReq=0
[T6-RELOAD] MaxStage=1-3 (was 1-3 before restart)  AP=185  SP=85  pendExp=14019 pendMeso=84119
[T6-RELOAD] all 9 present: job=true inv=true res=true stat=true skill=true boss=true stage=true sub=true off=true
```
- ✅ 9개(필수 6 + 선택 3) 전부 해석, 누락 0
- ✅ **저장→로드 왕복 확인** — `MaxStage=1-3`은 T5가 **이번 세션에만** 만든 값인데 재시작 후 살아남았다. 레지스트리를 통한 Save와 Load가 둘 다 동작한다는 직접 증거
- ✅ `AP=185` / `SP=85` (PlayerStat·PlayerSkill 복원), `pendExp=14019 pendMeso=84119` (PlayerOfflineReward 복원, 재시작 전 누적값과 정확히 일치)
- ✅ 오프라인 누적 규칙 회귀 없음 — `pending total exp=14019` = 이전 2,619 + 이번 11,400
- ✅ `logs(build)` 에러 0 / mlua diagnose errors=0 warnings=0

> ⚠️ 런타임 로그의 `[LEA-2011] TeleportToMap / GetValue is nil` 3건은 **검증용 임시 스크립트의 API 이름 오타**이며 게임 코드가 아니다. 올바른 API(`TeleportToMapPosition`)로 재실행해 위 결과를 얻었다.

---

### T6 — `PlayerDataRegistry` 도입

- **Goal**: `PlayerDBManager`가 영속 컴포넌트를 **등록제로** 다룬다. 신규 영속 컴포넌트를 추가할 때 등록 누락이 **구조적으로 불가능**해진다.
- **왜 지금인가**: 현재 **9개를 4개 블록(Load / OnLoaded / Save / OnSaved)에 하드코딩** 중이고, 하나만 빠뜨리면 **조용히 유실**된다 — 실제로 `PlayerStat`이 이 사고를 겪었다. Phase 3·4에서 **신규 영속 컴포넌트 3종**(`PlayerStageKillCount` · `PlayerDungeonEntry` · 오프라인 아이템 필드)이 들어오므로, 그 직전이 최저 비용 시점이다.
  > 📌 사용자가 "장비·저장 시스템이 안정된 후"로 명시적으로 연기했던 항목이며, **그 조건이 충족되어 이번 Phase에 착수**한다 (GDD 승인 완료).
- **필요 시스템·컴포넌트**: `PlayerDBManager` (`@Component`) + 신규 등록 인터페이스.
  - 기존 `GetOptionalComponents()`의 "부착 안 됐으면 경고 1회 후 건너뜀" 동작은 **유지**해야 한다 (nil 참조로 로드 전체를 죽이지 않기 위함).
  - 기존 `OnSavedToDB` 프로토콜(`contributedKeys` 지역 테이블 + 미확인 키 재시도)도 **그대로 보존**.
- **데이터**: DB 키 포맷 **변경 없음** (마이그레이션 불필요 — 이게 이 리팩터의 전제).
- **Done (검증) 기준**
  - AI 검증 가능: 기존 9개 컴포넌트 전부 저장/로드 회귀 없음 — `stop`/`play` 후 스탯·스킬·보스진행·스테이지·오프라인 값이 전부 복원.
  - AI 검증 가능: 등록 안 한 컴포넌트를 일부러 만들었을 때 **저장 대상에서 빠지는 것이 로그로 드러남**(조용한 실패 아님).
  - AI 검증 가능: 저장 주기 300초 · 빈 저장 스킵 동작 유지.
  - ⚠️ **needs user test**: DataStorage는 과금 대상이다. 리팩터 후 저장 호출 횟수가 늘지 않았는지 사용자 계정 기준으로 확인 권장.
- **의존**: 없음 (독립). **단 Phase 3 시작 전 완료 필수.**
- **Skills (예측)**: `msw-scripting` → `references/datastorage.md`, `references/verify-checklist.md`

---

### T7 — 문서 정합

- **Goal**: `project_status.md`가 현재 상태와 일치한다.
- **작업**
  - §1 `CoreVersion: 26.5.0.0` → **`26.7.0.0`** (`Environment/config` 실측값).
  - §3 맵 목록에 **`map/map0-0.map` = 안 쓰는 테스트 맵** 명시 (사용자 확인 완료). 정리 대상인지 판단은 Phase 1의 샘플 엔티티 정리 태스크와 함께.
  - §6 "앞으로 구현 순서"가 이제 GDD 로드맵과 이중 소유자다 → **GDD를 가리키는 포인터로 축약**할 것. 두 문서가 다른 순서를 주장하면 다음 세션이 어느 쪽을 따를지 알 수 없다.
  - §8 "MSW 기술적 교훈"에 **`Monster`의 리스폰 타이머 구조** 추가: `Dead()`가 `CorpseDuration`(시체 숨김)과 `RespawnDelay`(부활)를 **병렬로** 건다 → 재젠 간격은 `RespawnDelay` 단독이고, `CorpseDuration > RespawnDelay`면 **살아있는데 안 보이는** 상태가 된다. 코드만 봐서는 순차로 오해하기 쉬운 지점.
  - §4 몬스터 항목에 **"젠 위치 = `Monster` 엔티티"** 규약 명시 (오프라인 산식이 이 등식 위에 서 있음).
  - §4 몬스터 항목에 **"몬스터 수치는 `.model`과 배치된 맵 인스턴스에 이중으로 존재하며 런타임은 인스턴스 값을 쓴다"** 명시 (T1에서 발견).
  - §10 "보상 밸런스"의 **달팽이 메소 30** 기술이 실제(`map01/Snail01` 인스턴스 = **1000**)와 어긋남 → 값 확정 후 반영.
  - 🔴 §5 / §7의 **"map04 지형: 발판 0개 → 낙하"는 사실이 아니다** — 실측 발판 **42개**(x −9.85~12.55, y −0.02). 몬스터 30개를 정상 배치·착지 확인했다. 두 곳 모두 삭제/정정할 것.
  - §3 맵 목록에 **map01~04 각각 젠 위치 30개(`Snail_01`~`Snail_30`)** 배치 사실 반영.
  - §4에 **`StageFarmRateLogic`** 항목 신설 (분당 수급의 단일 소유자, 지연 집계 + `ApplyStageScale` seam).
  - T1~T6 완료 시 해당 항목(§5 미구현 목록, §12 A/B/C)에 반영.
- **Done (검증) 기준**: 문서 검토 — AI 검증 가능.
- **의존**: 없음. 단 **T1~T6 완료 후 최종 반영**.

#### ✅ T7 완료 기록 (2026-08-12)

**가장 중요한 변경 — 순서의 소유자를 하나로 만들었다.**
`project_status.md` §6("앞으로 구현 순서")과 §12("다음 수정점")가 각각 순서를 주장해, **새 세션이 어느 쪽을 따를지 알 수 없는 상태**였다. 여기에 GDD까지 생기면서 소유자가 셋이 됐다.
→ §6은 **GDD를 가리키는 포인터로 축약**, §12는 우선순위를 버리고 **"어디가 막혔고 어떤 패턴을 재사용하나"는 기술 메모**만 남김. 문서 최상단에도 "이 문서는 as-built만 소유한다"를 명시.

| 절 | 반영 내용 |
|---|---|
| 머리말 | 역할 선언(as-built 전용) + GDD/Phase/As-built 진입점 링크 |
| §1 | `CoreVersion` 26.5.0.0 → **26.7.0.0** / 맵 타입에 map0-0 포함 실측 |
| §2 | 포탈 4맵 이동 ⚠️→✅ + 신규 4행(맵이동↔스테이지 / 분당 수급 집계 / 몬스터 배치 / 저장 레지스트리) |
| §3 | `StageFarmRateLogic.mlua` 추가 · map0-0 = 미사용 테스트 맵 명시 · 젠 위치 30개 반영 |
| §4 | **젠 위치 = `Monster` 엔티티** 규약 / **모델↔맵 인스턴스 이중 소유** 경고 / `StageFarmRateLogic` 절 신설 / `ExpPerHour` 의미 재정의 / 오프라인 산식 교체 / 저장 3단계(레지스트리) |
| §5 | "map04 지형", "맵 이동↔스테이지 연동" 삭제(완료·오류) |
| §6 | **GDD 포인터로 축약** (이중 소유자 해소) |
| §6 리팩터 후보 | 7번 `PlayerDataRegistry` 완료 처리 |
| §7 | **"map04 발판 0개"는 사실이 아니었음** 정정(실측 42개) / 밸런스 항목을 T4 이관으로 갱신 |
| §8 | 신규 교훈 4건 — `Monster` 병렬 타이머 / `OnMapEnter` 클라 발화 / `TeleportToMap` 부재 / 부동소수점 나눗셈 순서 |
| §10 | 달팽이 리스폰 7.5초 · 30마리 배치 · 메소 1000 오버라이드 제거 이력 |
| §12 | A 드롭 모델 확정 반영 / B → T4 이관 / **C 완료** / F의 map04 항목 무효화 |
| 작업 전 체크 | 레지스트리·`GetEffectivePerMinute`·모델↔인스턴스 3개 규칙 추가 |

**남은 드리프트**: 없음. 조사 시점(T1)에 확인된 2건(`map0-0`, `EquipWindow.ui`)과 이번에 발견한 3건(CoreVersion, map04 발판, 메소 1000)이 전부 해소됐다.

---

## Risks / cautions

**MSW 무증상 실패 지점 (이 Phase에서 실제로 밟을 수 있는 것)**

- 🔴 **`.model` / `.map` / `.ui`는 반드시 빌더 경유.** 직접 JSON 편집 금지 (T1이 `.model`을 건드린다).
- 🔴 **`CorpseDuration > RespawnDelay`가 되면 살아있는데 안 보인다.** 두 타이머가 병렬이라 순서가 뒤집힌다. `RespawnDelay`를 1.2초 밑으로 내리지 말 것 (T1).
- 🔴 **집계 제외 3종을 빠뜨리면 방치 보상이 조용히 부풀려진다.** 훈련용 더미가 초당 수급을 만들어내는데 에러는 안 난다 (T2).
- 🟡 **`log_warning` 없는 폴백 금지.** `MapId` 빈 스테이지처럼 "값이 없어서 0"인 경우는 반드시 경고를 남긴다 — 오타와 의도한 기본값을 구분할 수 없게 된다 (`project_status.md` §8).
- 🟡 **새 영속 데이터를 넣을 때 `PlayerDBManager` 4개 블록 전부** — T6이 이 함정 자체를 없애는 작업이지만, T6 완료 전에 다른 태스크가 영속 필드를 추가하면 여전히 걸린다.
- 🟡 **DataStorage는 과금 대상** — `OnUpdate`/짧은 타이머 금지, 안 바뀌었으면 안 쓰기 (T6).
- 🟡 **`mlua` 타입 ↔ 빌더 typeKey**: `integer` → `long`, `number` → `double`.
- 🟡 **`UserDataSet:GetColumn`은 없는 컬럼에 `nil`이 아니라 `[LEA-3011]` 예외**를 던진다 → 컬럼 존재 확인은 `ds.Columns`로 (T3의 헤더 변경 시).

**계획상 리스크**

- ⚠️ **T4의 캘리브레이션이 이 Phase의 진짜 불확실성이다.** 이론 최대 처치 수와 실제 사냥 효율의 간극을 측정하기 전에는 곡선을 확정할 수 없다. 여기서 나온 실효율 계수가 방치/사냥 밸런스 전체를 결정한다.
- ⚠️ **T2의 스테이지별 배율 seam을 생략하면 Phase 1에서 재작성이 발생한다.** 배율은 Phase 1 데이터지만 **자리는 Phase 0에서** 만들어야 한다.
- ⚠️ **검증 한계**: MCP 마우스/키보드는 엔진 관리 UI 버튼을 못 누르고, `maker_logs`가 짧은 시간 내 동일 로그를 접을 수 있다. "몇 번 호출됐는지"를 로그 텍스트만으로 단정하지 말 것 — 스크린샷/사용자 확인과 교차검증.
