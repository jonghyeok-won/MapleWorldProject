# PROJECT_STATUS.md

> MapleStory Worlds (MSW) 프로젝트 인수인계 문서
> 최종 업데이트: 2026-08-12 (**Phase 0 T1~T3·T5~T7 완료** — 방치 보상이 맵의 몬스터에서 자동 산출되도록 전환 · 스테이지 배선 · 저장 레지스트리)
>
> 📌 **앞으로의 개발 순서는 이 문서가 아니라 [`Docs/MapleStageRPG-M1-GDD.md`](Docs/MapleStageRPG-M1-GDD.md)가 소유한다.**
> 이 문서는 **"지금 무엇이 어떻게 구현돼 있는가"(as-built)** 만 기술한다. 진행 중인 Phase의 상세는
> `Docs/MapleStageRPG-M1-Phase0.md`, 세션 간 진입점은 `Archive/As-built.md`.

> ✅ **전 항목 실기 검증 완료.** `refresh` → `logs(build)` 에러 0 → `play` → 런타임 로그까지 확인함.
> 이전 세션의 "미검증" 경고는 해소됨.
>
> 🔑 **계정 데이터는 2026-08-01에 초기화됨**(`maker_reset_data_storage`). 2026-08-02 검증 종료 시점
> 현재 Lv.3 / 스테이지 1-1 / **미수령 오프라인 보상 없음**(검증 중 수령 처리함). Play 시 마지막 접속
> 이후 경과분이 다시 정산되므로, 60초 이상 지나 있으면 수령 창이 뜬다.

---

## 1. 프로젝트 개요

- **플랫폼**: MapleStory Worlds (MSW), mLua 스크립트 기반
- **맵 타입**: MapleTile (`TileMapMode = 0`, 사이드뷰 플랫포머 · 발판 + 중력) — map01~04, BossMap01, map0-0 **전부 0** (실측 확인 2026-08-12)
- **장르**: 메이플스토리풍 사이드스크롤 액션 RPG (전투 · 스탯 성장 · 장비 · 스킬 · 다중 맵 이동 · 보스 게이트)
- **직업**: 현재 Adele 1종 (`JobDataSet` 1행). **코드는 다직업 대응 완료** — §4 "활성 직업" 참고
- **CoreVersion**: `26.7.0.0` (`Environment/config` 실측. 2026-08-12에 26.5.0.0에서 올라감 — 표기가 stale이었음)
- **기반**: MSW 기본 인벤토리/직업/아이템 샘플 위에 커스텀 기능을 확장하는 구조

### 워크스페이스 규칙 (필수 준수)
- `.mlua`/`.model` → `RootDesk/MyDesk/` (유일한 작업 영역)
- `.map` → `map/`, `.ui` → `ui/`
- `Global/`, `Environment/` → 읽기 전용 (단, `Global/DefaultPlayer.model`은 예외적으로 편집함)
- `.model`/`.ui`/`.map`은 **빌더 전용** (직접 JSON 편집 금지):
  - `ModelBuilder`: `.claude/skills/msw-general/scripts/model/msw_model_builder.cjs`
  - `MapBuilder`: `.claude/skills/msw-general/scripts/map/msw_map_builder.cjs`
  - `UIBuilder`: `.claude/skills/msw-ui-system/scripts/msw_ui_builder.cjs`

---

## 2. 현재 구현 완료된 기능

| 기능 | 상태 | 비고 |
|---|---|---|
| 플레이어 공격 (Ctrl) | ✅ | `DamageCalcLogic` 경유 |
| **몬스터 공용 베이스** | ✅ | `Monster` + `MonsterAI` 1벌로 모든 몬스터 처리 |
| 몬스터: 달팽이 (HP 500) | ✅ | 순찰(±3), 드랍, 5초 리스폰 |
| 몬스터: 훈련용 더미 (HP 1000) | ✅ | `IsPracticeTarget=true` (HP 0 시 리셋) |
| 몬스터: 거대버섯 (HP 100, 테스트 보스) | ✅ | `BossMap01`에 배치, `IsBoss=true`, Static |
| 몬스터 → 플레이어 접촉 데미지 | ✅ | 더미=0, 달팽이=5 |
| 몬스터 머리 위 체력바 | ✅ | PixelRenderer 팔로워 |
| 경험치/메소 보상 | ✅ | **메소 ±20% 랜덤 드랍**, 경험치 고정, 아이템 확률 드랍 — `RewardCalcLogic` 단일 소유자 |
| **드랍에 아이템 포함 가능** | ✅ | `DropItem.ItemId/ItemCount` — 인벤 만실 시 드랍 유지 |
| 효과음 5종 | ✅ | 공격/타격/피격/획득/사망 |
| 스탯 시스템 (STR/DEX/INT/LUK/공/마) | ✅ | AP 분배, 장비 합산, **DB 저장** |
| **데미지 공식 단일 소유자** | ✅ | `DamageCalcLogic` — 크리·방어·스킬계수 seam 확보 |
| **스탯창 UI (S)** | ✅ | 참고 이미지 기준 재구성, 전 항목 실데이터 연동 |
| **스킬 데이터 계층** | ✅ | `SkillData`/`SkillDataLogic`/`SkillDataSet.csv` (더미 50개) |
| **스킬창 UI (K)** | ✅ | 0~4차 탭 · 아이콘 · 습득 레벨 · SKILL POINT |
| **스킬 습득/레벨업** | ✅ | 레벨업당 SP +5, 서버 권위, DB 저장 |
| 장비 옵션 계산 계층 | ✅ | `GearStatCalcLogic` — 강화·잠재·세트 seam. `Docs/GearSystem-Design.md` |
| **소비아이템 사용 효과** | ✅ | `ItemUseLogic` — Heal/HealPercent/GainResource/GainExp |
| 공용 UI 관리 (UIManager) | ✅ | 창 등록/토글/최상단/ESC, **z-order 실동작 확정**, **토글 키 + 이벤트 수명까지 일원화** |
| **월드맵 UI (M)** | ✅ | 독립 `ui/WorldMap.ui` + `WorldMap.mlua`(`@Logic`), UIManager 등록 |
| **인벤토리 (I) / 장비창 (E) 분리** | ✅ | 예전엔 한 창을 두 키가 열었음. 이제 독립 UIGroup 2개 — §9 |
| **장비창 메이플 레이아웃** | ⚠️ | 슬롯 25개 배치 중 **10개만 실연동**, 나머지는 회색/자물쇠. 탭 캐시·펫·AD는 레이아웃만 |
| 포탈 4맵 이동 (↑키) | ✅ | map01→02 페어링 완료. **map04에도 발판 42개 있음** (예전 "지형 없음" 기술은 오류였음) |
| **맵 이동 ↔ 스테이지 진행도** | ✅ | `PlayerStageProgress.OnMapEnter` — 포탈·부활·GM이동 전부 포함. 되돌아가도 `MaxStageId` 유지 |
| **스테이지 분당 수급 자동 집계** | ✅ | `StageFarmRateLogic` — 맵의 젠 위치를 세어 분당 메소/경험치 산출. 방치 보상의 기준값 |
| **사냥터 몬스터 배치** | ✅ | map01~04 **각 30개** 젠 위치 (`Snail_01`~`Snail_30`), 리스폰 7.5초 |
| **저장 레지스트리** | ✅ | `PlayerDBManager` — 영속 컴포넌트 목록 1곳. 4개 블록 하드코딩 제거 |
| **보스 포탈 게이트 (1회성 보스 라운드)** | ✅ | 보스 처치 전까지 다음맵 포탈 잠금, 처치 시 해제 + 보스룸 입구 영구 잠금, **DB 영구 저장** |
| **플레이어 조회 단일 소유자** | ✅ | `PlayerLookupLogic` — `GetActiveJob`/`IsJobReady` (기존 7곳 중복 제거) |
| **MP 파생값 단일 소유자** | ✅ | `PlayerStat:GetMaxMp()/GetMp()` — HUD·스탯창이 같은 메서드를 읽음 |
| **GM 권한 판정 (보안)** | ✅ | `AdminLogic` — ProfileCode 화이트리스트 + Maker 플레이 예외. **fail-closed** |
| **장비 스타포스(강화)** | ✅ | 무기/방어구 15성, 장신구 10성. 성공/파괴/하락 전부 CSV 컬럼 |
| **장비 잠재능력** | ✅ | 등급별 가중 랜덤 3줄. `GearOptionLinesStruct` |
| **장비 추가옵션** | ✅ | 잠재와 **같은 타입 재사용**, 풀 Kind만 다름 |
| **획득량 버프 (메소/경험치/아이템)** | ⚠️ | `PlayerRateBonus` → `RewardCalcLogic` 3개 seam 배선 완료 + 영구/시간제 분리. **단 `SetSource` 호출부가 0개라 현재 전원 0%** — §4 참고 |
| **지급 단일 창구** | ✅ | `PlayerRewardLogic` — 경험치/재화/아이템/번들/원자적 지급 |
| **저장 신뢰성 (2단계)** | ✅ | 페이징·에러코드·재시도·300초 주기 + `OnSavedToDB` 미확인 키 재시도 |
| **스테이지 시스템** | ✅ | `1-1`/`2-3` 2단 구조를 단일 정수로 패킹. `StageDataSet.csv` |
| **오프라인 보상** | ✅ | 구간당 24h 상한, 스테이지 시간당 고정, 월정액 70%/일반 50%, **미수령분에 누적**, 영구 버프만 반영 |
| **오프라인 수령 UI** | ✅ | `ui/OfflineReward.ui` — 로그인 시 자동 팝업 + 수령 버튼 |
| 월정액(구독) | ⚠️ | `PlayerSubscription` 판별 지점만 존재. **결제 미연동이라 전원 50%** |

---

## 3. 현재 프로젝트 구조

```
RootDesk/MyDesk/
├── Combat/
│   ├── PlayerAttack.mlua           # Ctrl 공격 + 스윙 SFX
│   ├── PlayerHitHandler.mlua       # 플레이어 피격 → 사운드 + 로그 (HP 차감은 엔진이 자동)
│   ├── Monster.mlua                # ★ 공용 몬스터 (HP/사망/보상/리스폰/보스 게이트 연동)
│   ├── MonsterAI.mlua              # ★ 공용 AI (Patrol/Chase/Static)
│   ├── MonsterContactAttack.mlua   # 접촉 데미지
│   ├── MonsterSfx.mlua             # 타격/사망 사운드
│   ├── MonsterRewardLogic.mlua     # 경험치 지급 + 드랍 스폰 (@Logic, 실행부)
│   ├── RewardCalcLogic.mlua        # ★ 보상 수치 공식 단일 소유자 (@Logic) — 메소 변동폭/경험치·아이템 확률 + 향후 획득량 배율 seam
│   ├── MonsterHpBar.mlua           # 체력바 렌더러
│   ├── MonsterHpBarHost.mlua       # 체력바 스폰/연결
│   └── DamageCalcLogic.mlua        # ★ 데미지 공식 단일 소유자 (@Logic)
├── Drop/
│   ├── DropItem.mlua               # 메소 + 아이템(ItemId/Count)
│   └── DropPickupLogic.mlua        # Z키 획득 (@Logic)
├── Portal/
│   ├── PortalGate.mlua             # 텔레포트 + BossPortalComponent 잠금 체크
│   ├── PortalUseComponent.mlua
│   ├── BossPortalComponent.mlua    # ★ 보스 게이트 (잠금/해제/영구잠금/DB 재현)
│   └── BossPortalRegistryLogic.mlua # ★ BossKey → 게이트 포탈 엔티티 레지스트리 (@Logic)
├── WorldMap/
│   └── WorldMap.mlua               # ★ 월드맵 창 컨트롤러 (@Logic), M키 토글
├── Player/
│   ├── PlayerInputConfig.mlua
│   ├── PlayerLookupLogic.mlua      # ★ 플레이어 조회 단일 소유자 (@Logic) — GetActiveJob/IsJobReady
│   ├── PlayerRewardLogic.mlua      # ★ 지급 단일 창구 (@Logic) — Exp/Resource/Item/Bundle/Atomic
│   ├── PlayerRateBonus.mlua        # ★ 획득량 버프 (@Component) — 소스별 관리, 가산 %,
│   │                               #   영구/시간제 분리. ⚠️ SetSource 호출부 0개 (§4)
│   └── PlayerSubscription.mlua     # ★ 월정액 판별 (@Component) — 현재 전원 비활성
├── Stage/
│   ├── StageLogic.mlua             # ★ StageId 패킹/포맷 (@Logic) — Chapter*1000+Sub
│   ├── StageData.mlua              # ★ 스테이지 1행 (@Struct)
│   ├── StageDataLogic.mlua         # ★ StageDataSet 로더 (@Logic) + MapId 인덱스
│   ├── StageFarmRateLogic.mlua     # ★ 분당 수급 단일 소유자 (@Logic) — 젠 위치 자동 집계
│   ├── PlayerStageProgress.mlua    # ★ MaxStageId (@Component, DB 저장) + OnMapEnter 배선
│   ├── StageDataSet.csv            # ★ 1-1 ~ 10-10 (100행) + Difficulty/BossDifficulty/RewardScale
│   └── StageDataSet.userdataset
├── Offline/
│   ├── OfflineRewardLogic.mlua     # ★ 정산/수령 (@Logic) — 24h 상한, 70%/50%
│   ├── PlayerOfflineReward.mlua    # ★ 마지막 접속 시각 + 미수령 보상 (@Component, DB)
│   └── OfflineRewardWindow.mlua    # ★ 수령 창 컨트롤러 (@Logic) — 자동 팝업
├── UI/
│   ├── UIManager.mlua              # ★ 창 관리 (@Logic) — 등록/토글/최상단/ESC + 토글키 + 이벤트 수명
│   ├── UIWindowId.mlua             # ★ 창 ID 상수 (@Logic) — WorldMap 포함
│   └── WindowFocusManager.mlua     # ☠ DEAD CODE — 호출부 0개. 파일 상단 경고 배너 참고
├── StatWindow/
│   └── StatWindow.mlua             # 스탯창 컨트롤러 (@Logic)
├── SkillWindow/
│   ├── SkillWindow.mlua            # 스킬창 컨트롤러 (@Logic)
│   ├── SkillData.mlua              # ★ 스킬 1행 (@Struct)
│   ├── SkillDataLogic.mlua         # ★ SkillDataSet 로더 (@Logic)
│   ├── PlayerSkill.mlua            # ★ SP/습득레벨 (@Component, 플레이어 부착)
│   ├── PlayerSkillChangedEvent.mlua # ★ (@Event)
│   ├── SkillDataSet.userdataset    # ★ 메타
│   └── SkillDataSet.csv            # ★ 더미 50개 (0~4차 × 10)
├── Inventory/
│   ├── InventoryUILogic.mlua       # I키 → 인벤 토글 (E는 UIEquipWindow 소관). 시작 장비 지급도 여기
│   ├── Core/
│   │   ├── PlayerDBManager.mlua    # 저장/로드 배치 (Stat·Skill·**BossProgress** 등록됨)
│   │   ├── PlayerStat.mlua         # 스탯 컴포넌트
│   │   ├── PlayerJob.mlua          # 직업/레벨/경험치 + ★ActiveJob
│   │   ├── PlayerInventory.mlua    # 인벤/장비 (서버·클라 로직 통합됨)
│   │   ├── PlayerResource.mlua     # 재화
│   │   ├── Enums/
│   │   │   ├── StatTypeEnum.mlua
│   │   │   ├── AttackTypeEnum.mlua
│   │   │   ├── PlayerJobCodeEnum.mlua      # Adele=10
│   │   │   └── ItemCategoryEnum.mlua       # (사용효과 제거됨)
│   │   ├── Events/PlayerStatChangedEvent.mlua
│   │   ├── Logic/
│   │   │   ├── ItemUseLogic.mlua           # ★ 소비아이템 효과
│   │   │   ├── GearStatCalcLogic.mlua
│   │   │   └── ItemFactoryLogic.mlua
│   │   └── Data/  (JobData / ItemGearData / GearUpgradeData / *.csv)
│   └── UI/
│       ├── UIInventory.mlua        # 인벤 창 컨트롤러 (@Component, 그룹 내부) — 아이템 그리드 전용
│       ├── UIEquipWindow.mlua      # ★ 장비창 컨트롤러 (@Logic) — E키, 탭 4종
│       ├── UIEquippedGearPanel.mlua# 장비 슬롯↔장착아이템 매핑 + 아바타 (장비창이 소유)
│       ├── UIInventoryTabHolder.mlua / UIInventoryTab.mlua
│       ├── UIInventoryGrid.mlua / UIInventoryGridCell.mlua / UIItemSlot.mlua
│       └── UIEquipPopup.mlua / UIUsePopup.mlua / UIEquippedGearGridCell.mlua
├── Resource/
│   ├── ResourceTypeEnum.mlua       # ★ Meso=1 / Dia=2
│   └── (기존 재화 시스템)
├── Models/
│   ├── Monsters/Snail.model, GiantMushroom.model(테스트 보스, HP100)
│   ├── MapObjects/TrainingDummy.model, MesoDrop.model, MonsterHpBar.model
│   ├── Terrain/Portal.model
│   └── UI/UIInventory.model        # ☠ DEAD — ui/Inventory.ui로 대체됨. JSON이라 파일 내 경고 불가,
│                                   #   이 줄이 유일한 표식. 새 인벤 작업은 ui/Inventory.ui에서 할 것
└── Util/

map/  map01~04.map (전부 MapleTile, 각각 젠 위치 30개), BossMap01.map(테스트 보스룸)
      map0-0.map — **안 쓰는 테스트 맵** (사용자 확인 2026-08-12. 정리 대상이나 참조 없음)
ui/   DefaultGroup.ui, PopupGroup.ui, StatWindow.ui, SkillWindow.ui, Inventory.ui, WorldMap.ui,
      OfflineReward.ui, EquipWindow.ui
Global/ DefaultPlayer.model (커스텀 컴포넌트 15개 부착)
```

### DefaultPlayer.model 부착 커스텀 컴포넌트 (15개)
`PlayerDBManager`, `PlayerJob`, `PlayerInventory`, `PlayerInputConfig`, `PlayerResource`,
`PlayerAttack`, `PlayerHitHandler`, `PortalUseComponent`, `PlayerStat`, `PlayerSkill`,
`PlayerBossProgress`, **`PlayerStageProgress`**, **`PlayerSubscription`**,
**`PlayerOfflineReward`**, **`PlayerRateBonus`**

> ⚠️ `Global/`은 원칙상 읽기 전용이고 `ModelBuilder`도 `Global/*.model`을 read 전용으로 라우팅한다.
> 이 파일 하나만 프로젝트의 명시적 예외(§1)이며, **커밋돼 있어 `git checkout -- Global/DefaultPlayer.model`로
> 복구 가능**하다는 전제 하에 ModelBuilder로 편집했다. 다른 `Global/` 파일은 절대 쓰지 말 것.

---

## 4. 주요 클래스/스크립트 역할

### 몬스터 (공용 베이스 — 신규 몬스터는 `.model`만 만들면 됨)
- **Monster** (`Component`): HP/피격/사망/보상/리스폰/보스 게이트 연동. 몬스터별 차이는 전부 `.model` 값.
  - `MaxHp`, `ExpReward`, `MesoReward`, `DropItemId/Count`, **`DropItemChance`(0~100, 기본 100)**, `DropModelId`, `RespawnOn`, `RespawnDelay`, `CorpseDuration`
  - **`IsBoss`(bool) / `LinkedPortal`(EntityRef)** — 보스로 지정 시 사망하며 `LinkedPortal`의 `BossPortalComponent`에 통지
  - `IsPracticeTarget=true` → HP 0에서 죽지 않고 만피 리셋(훈련용 더미)
  - `RespawnOn=false` → 시체 후 `Destroy()` (스포너용 경로)
  - 사망 시 `StateComponent:ChangeState("DEAD")`, 리스폰 시 `"IDLE"` (DEAD 잠금 규칙 준수)
  - `GrantRewards()`는 `RewardCalcLogic`을 거쳐 최종 메소/경험치/아이템 드랍 여부를 계산 (아래 "보상 계산" 참고)
- **MonsterAI** (`Component`): 이동 + 스프라이트. `Behavior` 값으로 동작 전환.
  - `"Patrol"` 스폰 지점 ±`PatrolRange` 왕복 / `"Chase"` `DetectRange` 내 최근접 플레이어 추적 / `"Static"` 고정
  - `Behavior` 문자열은 `OnBeginPlay`에서 `BehaviorMode` 정수(0/1/2)로 **1회 해석**. `OnUpdate`는 정수만 비교.
    **오타(`"chase"` 등)는 이제 `log_warning`을 남기고 Patrol로 폴백** — 예전엔 무증상이었음.
  - Chase는 `ScanInterval`(0.25초) 주기 스캔 + `DetectRange × LoseRangeFactor` 히스테리시스
  - 클립은 `StandRUID`/`MoveRUID`/`DieRUID` 프로퍼티 (Pattern A — 스크립트가 `SpriteRUID` 직접 지정)
- **MonsterContactAttack / MonsterSfx / MonsterHpBarHost**: 이전과 동일, 전부 재사용 컴포넌트.
- **MonsterHpBar**: HP 소스 컴포넌트를 최초 1회만 `GetComponent`하고 캐시(`HpSource`). 예전엔 몬스터마다 매 프레임 문자열 조회였음.
- **MonsterRewardLogic** (`@Logic`): **`GrantKillRewardWithItem(...)` 단일 진입점.** 최종 확정된 수치를 받아 지급/스폰만 수행.
  아이템 없는 드랍은 `itemId = 0`으로 호출 (예전의 no-item 오버로드 `GrantKillReward`는 호출부 0개라 제거됨).

> 🔑 **젠 위치 = `script.Monster`를 단 엔티티 1개.** `OnBeginPlay`가 `SpawnPos`를 기억하고 `Respawn()`이 그 좌표로 되돌리며, 살아있는 동안엔 리스폰 타이머가 존재하지 않는다 → **"그 자리의 몬스터가 살아있으면 재젠 없음"이 구조적으로 보장된다.** `StageFarmRateLogic`의 분당 처치 수 계산이 이 등식 위에 서 있으므로, 별도 스포너를 도입할 때는 이 규약을 먼저 확인할 것.

> 🔴 **몬스터 수치는 `.model`과 배치된 맵 인스턴스에 이중으로 존재하고, 런타임은 인스턴스 값을 쓴다.**
> `MapBuilder.placeModel`이 모델의 `Values`를 맵 인스턴스의 `@components`로 **미러링**하기 때문이다. `.model`만 고치면 이미 배치된 엔티티는 옛 값 그대로 돈다(2026-08-12 리스폰 주기 변경에서 실제로 밟음).
> → HP/보상/리스폰을 바꿀 땐 **모델 + 배치된 맵 인스턴스 양쪽**을 패치하거나, `placeModel`로 다시 깔 것.

> **새 몬스터 추가 = `.model` 1개, 스크립트 0개.**
> ```javascript
> b.component("script.Monster").component("script.MonsterAI")
>  .value("script.Monster", "MaxHp", 300.0, "double")
>  .value("script.MonsterAI", "Behavior", "Chase", "string")
>  .value("script.MonsterAI", "DetectRange", 6.0, "double")
> ```

### 보상 계산 (`RewardCalcLogic`)
- **RewardCalcLogic** (`@Logic`): **"실제로 얼마나 지급되는가"의 단일 소유자.** `Monster.model`의 `MesoReward`/`ExpReward`/`DropItemChance`는 디자인 기준값이고, 이 Logic이 그 위에 공식을 적용한다.
  - `CalcMesoDrop(base, killer)`: base × [0.8~1.2] 랜덤 (예: 100 → 80~120) → `ApplyMesoRateBonus` seam
  - `CalcExpReward(base, killer)`: 고정 지급 → `ApplyExpRateBonus` seam
  - `RollItemDrop(chancePercent, killer)`: 확률 판정 → `ApplyItemRateBonus` seam
  - **3개 seam은 모두 `isOffline` 인자를 받는다** (`ApplyMesoRateBonus(amount, killer, isOffline)`). 사냥 경로는 `false`, 오프라인 정산은 `true` — `true`면 **영구 버프만** 합산한다(아래 `PlayerRateBonus` 참고).
    mlua LSP가 인자 생략을 `does not have enough arguments` 에러로 막으므로, 새 호출부가 플래그를 빠뜨려 온라인 버프가 오프라인에 새는 일은 구조적으로 불가능하다.
  - **향후 "메소/경험치/아이템 획득량 옵션"은 이 3개 seam에 배율만 추가하면 됨** (현재는 소스가 없어 사실상 pass-through, `DamageCalcLogic`과 동일 패턴)
- 새 몬스터/레벨 추가 시 `.model`의 4개 값(`MesoReward`/`ExpReward`/`DropItemId`/`DropItemChance`)만 바꾸면 되고 공식은 건드릴 필요 없음.

### 보스 포탈 게이트 (1회성 보스 라운드)
- **BossPortalComponent** (`Component`, 포탈 엔티티에 `PortalGate`와 함께 부착):
  - `IsLocked`(`@Sync`, 기본 true) / `BossesRemaining`(기본 1, 여러 보스 요구 시 증가)
  - `LockedColor`/`UnlockedColor` — 잠금 상태에 따라 `SpriteRendererComponent.Color` 자동 전환
  - `CloseOnUnlock`(EntityRef) — 이 포탈이 풀리는 순간 **다른 포탈**(보통 보스룸 입구)을 `ForceLock()`으로 영구 잠금 → 1회성 보스전 구현
  - `BossKey`(string) — DB/레지스트리 조회용 식별자. 비어있으면 저장 대상에서 제외
  - `NotifyBossDefeated(killer)` — `Monster`가 사망 시 호출. `BossesRemaining` 0 도달 시 해제 + `CloseCompanionPortal()` + `PersistClear(killer)`
  - `ForceUnlockedState()` — 재접속 시 이미 깬 게이트를 즉시 재현(해제+동반 포탈 잠금)할 때 사용, DB 재기록 없음
- **BossPortalRegistryLogic** (`@Logic`): `BossKey → 게이트 포탈 Entity` 매핑. 모든 정적 맵의 포탈이 월드 부팅 시(플레이어 접속 전) 자동 등록.
- **PlayerBossProgress** (`Component`, 플레이어 부착): 플레이어별 "클리어한 BossKey 목록"을 DB에 저장. 로드 완료 시 `ReplayClearedGates()`로 이미 깬 게이트를 즉시 재현 → **재접속해도 보스룸 재입장 불가, 다음맵 포탈은 계속 열려있음.**
- **PortalGate**: `TeleportPlayer` 진입 시 같은 엔티티의 `BossPortalComponent.CanUse()`를 확인, 잠겨있으면 이동 거부. 컴포넌트가 없으면(일반 포탈) 기존과 동일 동작.
- **현재 테스트 배치**: `map01/PortalTo02`(BossKey=`"BossMap01"`, map02로 연결) ↔ `map01/PortalToBoss`(BossMap01 입구) ↔ `BossMap01/GiantMushroom01`(HP100 테스트 보스, `LinkedPortal`→PortalTo02) ↔ `BossMap01/PortalToMap01`(귀환용).

### 월드맵 UI
- **WorldMap** (`@Logic`, `RootDesk/MyDesk/WorldMap/WorldMap.mlua`): `ui/WorldMap.ui`(독립 root UIGroup) 등록 + 닫기 버튼 바인딩 + M키 → `_UIManager:Toggle(_UIWindowId.WorldMap)`.
- 기존에 `ui/Inventory.ui` 내부에 인벤토리 Panel과 형제로 잘못 들어있던 월드맵 프리셋을 독립 `.ui`로 분리 — 인벤토리 열림/닫힘과 무관하게 M키로 단독 토글 가능.

### 플레이어 조회 (`PlayerLookupLogic`)
- **PlayerLookupLogic** (`@Logic`, `RootDesk/MyDesk/Player/PlayerLookupLogic.mlua`): **"플레이어 → 컴포넌트 → 값" 조회 체인의 단일 소유자.**
  - `GetActiveJob(playerEntity) -> integer` — 중간 nil은 전부 흡수하고 `_PlayerJobCodeEnum.None`으로 폴백. 호출부가 isvalid 분기를 쓸 필요 없음
  - `IsJobReady(playerEntity) -> boolean` — 직업 데이터 초기 동기화 완료 여부. 직업 수치를 그리는 UI의 게이트
- ⚠️ 과거 `player → PlayerJob → isvalid → GetActiveJob()` 체인이 **7곳에 복제**돼 있었고, 그중 3곳은 이름만 다른 private 래퍼(`ResolveJobCode`/`GetActiveJob`/`GetJobCode`)였음. 전부 이 Logic 위임으로 교체됨.
- **새 코드에서 직업을 조회할 때 `player.PlayerJob:GetActiveJob()`를 직접 쓰지 말 것** — `_PlayerLookupLogic:GetActiveJob(player)`를 쓸 것.

### 스탯/데미지
- **DamageCalcLogic** (`@Logic`): **모든 데미지의 단일 소유자.**
  - `CalcPlayerDamage(attacker, defender)` ← `PlayerAttack.CalcDamage`, `PlayerStat.CalcDamage`
  - `CalcMonsterDamage(flat, attacker, defender)` ← `MonsterContactAttack.CalcDamage`
  - 파이프라인: `CalcBaseDamage → ApplySkillCoefficient → ApplyCritical → ApplyDefense`
  - 뒤 3개는 현재 pass-through **seam** (크리티컬은 `CriticalRate=0`이라 비활성)
  - 직업 조회는 `_PlayerLookupLogic:GetActiveJob` 위임 (자체 `ResolveJobCode` 제거됨)
- **PlayerStat** (`Component`): STR/DEX/INT/LUK + AbilityPoints(레벨당 +5). `CalcDamage()`는 `DamageCalcLogic` 위임 래퍼.
  - **`GetMaxMp()` / `GetMp()` — MP 파생값(`BaseMp + 레벨 × MpPerLevel`)의 단일 소유자.**
    HUD(`UIMyInfo`)와 스탯창이 **같은 메서드**를 읽으므로 두 표시가 어긋날 수 없음.
    실제 MP 시스템이 생기면 이 두 메서드 본문만 교체하면 되고 표시 코드는 손댈 필요 없음.
- ⚠️ **`PlayerAttack.AttackDamage`는 더 이상 사용되지 않음.** `CalcDamage`는 `DamageCalcLogic`만 호출한다
  (예전엔 폴백 판정용 `GetComponent("script.PlayerStat")`를 한 번 더 해서 타격마다 조회가 2회였음).
  `PlayerStat` 부재 시 폴백값이 100 → 1로 바뀌었으나, `PlayerStat`은 `DefaultPlayer.model`에 항상 붙어 있어 도달 불가 경로.
- **JobData**: `AttackType`(물리→Atk / 마법→Matk), `MainStat`, `SubStat`.

### 활성 직업 (다직업 대응)
- **PlayerJob.ActiveJob** (`@Sync integer`) + `GetActiveJob()` / `GetFirstUnlockedJob()` / `SetActiveJob()`
  - `GetActiveJob()`은 미지정 시 **첫 해금 직업으로 폴백**하므로 호출부가 직업을 알 필요 없음
  - `UnlockJob` 시 첫 직업이면 자동 지정, DB에 저장
- **JobDataLogic:GetStartingJobCode()** — 신규 플레이어 시작 직업을 `JobDataSet`의 최소 `Sort` 행에서 결정
- ⚠️ 과거 7곳에 있던 `_PlayerJobCodeEnum.Adele` 하드코딩은 **전부 제거됨**. 새 코드에서 직업을 직접 명시하지 말 것.

### 레벨 / 경험치 곡선 (2026-08-13 교체 — 지수 → 다항식)
- `10BasicStatDataSet.csv` — **최대 200레벨**, **`MaxExp[L] = 727 × L²`**.
- CSV 컬럼은 **레벨당 요구치(`MaxExp`)** 이고, **누적(`AccumulatedExp`)은 로더가 합산**한다. 둘을 혼동하지 말 것.

| 레벨 | 요구치 | 누적 | 방치(50%) 도달 |
|---:|---:|---:|---:|
| 1 | 727 | 727 | — |
| 50 | 1,817,500 | 31,206,475 | 12일 |
| 100 | 7,270,000 | 245,980,450 | **60일** |
| 200 | 29,080,000 | **1,953,230,900** | 268일 |

- 🔑 **`727`은 임의값이 아니라 "방치 50%로 100레벨 = 60일"을 만족하도록 역산한 계수다.** 몬스터 경험치를 읽기 쉬운 값(1-1에서 5)으로 고정하고 계수를 풀었다.
- ⚠️ **예전 `×1.05` 지수 곡선에서 바꾼 이유**: 지수는 꼬리가 폭발해 "점점 오래 걸림"이 아니라 **사실상 도달 불가**가 된다. 다항식(제곱)이면 보상이 난이도에 선형으로 붙을 때 **레벨당 소요 시간이 선형으로 증가**한다 — 이것이 의도한 체감이다.
- 레벨당 소요(방치): L10 0.06일 → L50 0.58일 → L100 1.34일 → L200 2.85일.

- **레벨업 판정은 "이상(≥)"** — `FindCurrentLevel`의 `AccumulatedExp <= accExp`. 딱 맞게 채우면 레벨업한다.
- `AddExp`는 `GetMaxAccExp`로 **하드 클램프**한다. 만렙이면 경험치가 전혀 안 들어가고 `prevExp == nextExp`로 조기 반환한다 — "레벨업이 안 된다"는 신고가 오면 **먼저 CSV 행 수를 의심할 것**(§7 사례).
- ⚠️ 로더가 `level ~= i`(행 인덱스 불일치)면 **로드를 통째로 실패**시킨다. 레벨 추가는 **1부터 빈 번호 없이 순서대로**.

### 스킬
- **SkillData** (`@Struct`) / **SkillDataLogic** (`@Logic`): `SkillDataSet.csv` 로더.
  - 3중 인덱스: `TableData[id]`, `TierTable[job][tier][slot]`, `MaxTier[job]`
  - 조회: `GetData(id)`, `GetSkill(job, tier, slot)`, `GetTierSkills(job, tier)`
- **PlayerSkill** (`Component`, 플레이어 부착): SP + 습득 레벨.
  - `SkillPoints` (`@Sync`), `SkillLevels` (table — `@Sync` 불가라 RPC로 미러링)
  - `JobLevelChangedEvent` → **레벨당 `SkillPointsPerLevel`(=5)** 지급 (다단계 레벨업 일괄 처리)
  - `RequestLearnSkill(id)`(클라) → `LearnSkill(id)`(서버 권위)
  - `CanLearnSkill(id)` — SP 잔량 · 스킬 존재 · `MaxLevel` 미만. **클라 UI 회색 처리와 서버 검증이 같은 함수 사용**
  - DB: `PlayerSkill` 키에 `{SP, Levels}` JSON

### 장비 확장 — 스타포스 / 잠재 / 추가옵션 (신규, `Docs/GearSystem-Design.md` 4·5단계)

**설계 핵심: 잠재와 추가옵션이 같은 타입을 공유한다.**
`GearOptionLinesStruct`(Grade + N개 `(OptionType, Value)` 라인) 하나를 둘이 쓴다. 차이는 **어느 풀 Kind에서 뽑는가 / 몇 줄인가 / 어느 등급인가** 3개 입력뿐이고, 롤 코드도 `RollInto` 하나다.
> 나중에 "에디셔널 잠재"를 추가할 때: **CSV의 `Kind` 값 1개 + `ItemGearStruct` 필드 1개 + `Accumulate` 3줄.** 새 구조체도 새 롤 로직도 없다.

| 파일 | 역할 |
|---|---|
| `Data/ItemStruct/GearOptionLinesStruct.mlua` | 잠재·추가옵션 **공용** 라인 컨테이너 (직렬화 포함) |
| `Data/GearData/GearEnhanceData.mlua` | 강화 1단계분 (증분 옵션 + 성공/파괴/하락률 + 비용) |
| `Data/GearEnhanceDataLogic.mlua` | (Pool,Level) 인덱스 + **1~N 누적합 로드 시점 사전계산** |
| `Data/GearData/GearOptionPoolData.mlua` | 가중 랜덤 후보 1행 |
| `Data/GearOptionPoolDataLogic.mlua` | (Kind,Pool,Grade) 버킷 + 가중치합 사전계산 + `RollInto` |
| `Logic/GearEnhanceLogic.mlua` | 서버 권위 강화 실행 |
| `Logic/GearOptionRollLogic.mlua` | 서버 권위 잠재·추가옵션 재설정 |

**성능 설계 2가지**
- **강화 누적합 사전계산**: +15 장비 보너스는 1~15행 합인데 스탯 재계산마다 돌면 부위 수 × 성수만큼 순회. 로드 시 1회 계산 → 조회는 테이블 룩업 + `AddStruct` 1회.
- **가중치 합 사전계산**: 롤 1회 = `RandomIntegerRange` 1번 + 목록 워크.

**직렬화 (구세이브 무마이그레이션)**
- `'G'` 레이아웃 **무변경**. 잠재는 `'P'`, 추가옵션은 `'B'` **별도 키** (라인 수가 가변이라 고정 인덱스에 넣으면 깨짐).
- 키가 없으면 미보유로 처리. 롤이 없는 아이템은 컨테이너를 **할당조차 안 하고 키도 안 쓴다**(DataStorage 과금 대비).
- 실측: `G=4,5,0,-1  P=4,30,8,42,8,42,6  B=0,5,4,2,1` → 역직렬화 왕복 완전 일치.

**판단이 필요했던 것 3가지**
| 항목 | 결정 | 이유 |
|---|---|---|
| 강화 실패 페널티 | **CSV 컬럼으로 3종 전부 지원**(`DestroyRate`/`DowngradeRate`/유지). 기본 10성까지 무페널티 | 데이터로 흡수해 결정을 미룸 |
| 착용 중 강화 | **거부**(`Item_Attached`) | 파괴 시 `AttachedNormalGearItems`에 dangling 참조. `RequireUnequipped = false` 한 줄로 뒤집힘 |
| 착용 중 재설정 | **허용** | 파괴가 없고 `NotifyGearChanged`로 캐시 즉시 갱신 |

**새 장비 추가 = CSV 2행, 코드 0줄** (`ItemDataTable.csv` + `ItemGearDataSet.csv`). 스탯·추가옵션·잠재·스타포스가 자동으로 붙는다.

**호출 API** (UI 미구현이라 현재는 호출로만 동작)
```lua
_GearEnhanceLogic:RequestEnhanceGear(guid)
_GearOptionRollLogic:RequestRerollPotential(guid)
_GearOptionRollLogic:RequestRerollBonusOption(guid)
```

### 저장 시스템 (`PlayerDBManager`) — 2단계 개선
DataStorage는 **과금 대상**이라 신뢰성과 비용이 같이 걸린다. `msw-scripting/references/datastorage.md` §8 프로토콜 기준으로 정비함.

**1단계 — 신뢰성 (조용히 실패하던 것들)**
| 문제 | 수정 |
|---|---|
| 페이징에서 `LoadNextPageAndWait()` 누락 | 에러코드 검사 후에만 커서 이동. 예전엔 페이지 fetch 실패가 **부분 로드 후 그 상태를 정상 데이터에 덮어썼음** |
| 로그아웃 저장 반환값 미검사 | `ReportSaveResult`가 `ResourceExhausted`(1000005)/`PartialFailure`(1000006)/기타를 구분해 로그 |
| 주기 저장 콜백이 빈 껍데기 | 동일 |
| 로드 실패 = 세션 영구 사망 | 3회 재시도(3초 간격). 최종 실패 시 **저장을 계속 비활성으로 두고 log_error** (기본값으로 정상 데이터를 덮는 것보다 안전) |
| 빈 저장도 요청 발사 | `next(saveData) == nil` 스킵 |
| 저장 주기 60초 | **300초**(1st-party 권장). 같은 세션에 Credit 1/5 |

**2단계 — `OnSavedToDB` 프로토콜**
발견 사실: **`IsSaveDB`를 끄는 컴포넌트가 `PlayerResource` 하나뿐**이었고, 그것도 `BatchSet` 결과를 보기 **전에** 껐다(= PartialFailure 시 영구 유실). 나머지 5개는 한 번 켜지면 안 꺼져 매 저장마다 전 도메인 재직렬화(Credit 낭비).

```
SaveToDB     → 직렬화 후 IsSaveDB = false, contributedKeys[myKey] = true
OnSavedToDB  → 내가 기여한 키인데 successKeys에 없으면 IsSaveDB = true (재시도)
               성공이면 아무것도 안 함 ← 라운드트립 중 발생한 변경을 지우지 않기 위해
```
- `contributedKeys`가 **호출마다 새로 만들어지는 지역 테이블**이라 로그아웃 저장과 진행 중인 주기 저장이 겹쳐도 서로의 기록을 덮지 않는다.
- 레퍼런스는 세터마다 `SaveGeneration += 1`을 요구하지만, 그러면 `IsSaveDB = true` 지점 20곳 이상을 고쳐야 해서 **등가이면서 세터 수정 0곳인** 위 방식을 택함.
- 신규 영속 컴포넌트 3종은 `GetOptionalComponents()`를 거쳐 **부착 안 됐으면 경고 1회 후 건너뜀** — nil 참조로 로드 전체를 죽이지 않는다.

**3단계 — 레지스트리 (2026-08-12, §6 후보 7번 완료)**

컴포넌트 이름이 Load/OnLoaded/Save/OnSaved **4곳에 따로** 적혀 있던 것을 **목록 1곳**으로 합쳤다.

| | 전 | 후 |
|---|---|---|
| 이름이 적힌 곳 | 4곳 | `GetRequiredComponentNames()` + `GetOptionalComponentNames()` |
| 새 영속 컴포넌트 추가 | 4곳 수정, 하나 빠뜨리면 **조용히 유실** | **목록에 이름 1줄** |
| 필수 컴포넌트 누락 | nil 역참조로 로드 사망 | `log_error` + **로드 중단**(저장 비활성 유지) |

- 네 단계가 전부 `ResolvePersistentComponents()` 하나만 호출한다 → **"Load엔 넣고 Save엔 빠뜨리는" 버그를 표현할 수 없다.** `PlayerStat` 유실 사고의 근본 원인이 제거됨.
- **순서 보존** — 배열. `PlayerJob`이 먼저 복원돼야 활성 직업을 읽는 컴포넌트들이 성립한다.
- 필수/선택의 실패 양상이 다르다: **필수 누락 = 로드 중단**(도메인 없이 로드 후 저장하면 기본값이 실데이터를 덮음), **선택 누락 = 경고 1회 후 건너뜀**(`Global/DefaultPlayer.model`은 손으로 부착해야 하므로 정당한 부재).
- 기존 보호장치 전부 보존: `contributedKeys` 지역 테이블 / `OnSavedToDB` 미확인 키 재시도 / 300초 주기 / 빈 저장 스킵 / 로드 재시도 3회.
- 📌 **완전 자기등록(self-registration)은 하지 않았다** — `OnBeginPlay` 순서 의존이 새로 생긴다. 실제 사고 원인("4곳 중 3곳만 수정")은 목록 1곳으로 이미 제거됐다.
- 실측: `stop`→`play` 왕복 후 `resolved=9 missingReq=0 loadOk=true`, `MaxStage`/`AP`/`SP`/오프라인 누적분 전부 복원.

### 아이템
- **ItemUseLogic** (`@Logic`): 소비아이템 효과. 핸들러 시그니처 `fn(playerEntity, params) -> boolean`.
  - 기본 제공: `Heal` / `HealPercent` / `GainResource` / `GainExp`
  - `PlayerInventory:UseItem`이 **소비 전에** `HasHandler`로 검사 → 미구현 효과가 아이템을 먹지 않음
  - 추가 = `Init()`에 항목 1줄 + `ItemDataSet` 행 1개
- **PlayerInventory**: 장착/해제 뮤테이션을 `ApplyAttachLocal(job, guid, force)` / `ApplyDetachLocal(job, cat)` **공용 1벌**로 통합.
  - `force=false`(서버, 슬롯 점유 시 에러코드) / `force=true`(클라, 서버 결과 미러링)
  - 단일·대량(GM) 경로 모두 이 함수 경유 → 새 장착 규칙을 한 곳에만 작성

### 지급 단일 창구 (`PlayerRewardLogic`) — 신규
**"플레이어에게 무언가를 준다"의 유일한 창구.** `RewardCalcLogic`(얼마를 줄지)과 역할이 다르다 — 이건 **실제로 주고 성공 여부를 돌려준다**.

| 메서드 | 용도 |
|---|---|
| `GrantExp(player, amount, reason)` | 활성 직업에 경험치. **만렙이라 실제로 안 들어가면 `false` + 경고** |
| `GrantResource(player, type, amount, reason)` | 메소/다이아 등 |
| `GrantItem(player, itemId, count, reason)` | 아이템 1종. 인벤 만실이면 `false` |
| `GrantBundle(player, bundle, reason)` | `{Exp, Resources, Items}` 한 번에. **의도적으로 비원자적** |
| `GrantItemsAtomic(player, items, reason)` | **전부 아니면 전무** (우편/오프라인 수령용) |

- 전부 `@ExecSpace("ServerOnly")` — 클라는 스스로에게 지급 불가.
- 기존 3경로(`MonsterRewardLogic:GrantExp` / `DropPickupLogic` 메소·아이템 / `ItemUseLogic`의 `GainResource`·`GainExp`)가 **전부 이 창구로 위임**. 공개 시그니처는 유지해 호출부 무수정.
- 모든 지급이 `[PlayerReward] 닉네임 <- ... (reason)` 한 줄 로그로 남는다.

### 획득량 버프 (`PlayerRateBonus`) — 배선만 완료, **생산자 없음**
- 메소 / 경험치 / 아이템드롭률 **3종을 한 컴포넌트가 소유**. 소스별(`SetSource("PotionA", 50, 100, 0, 3600)`)로 관리해 버프 만료가 영구 보너스를 지우지 않음.
- **가산 방식**(20% + 30% = +50%). 아이템은 확률을 올리고 100%로 캡.
- `RewardCalcLogic`의 `ApplyMesoRateBonus`/`ApplyExpRateBonus`/`ApplyItemRateBonus`가 이걸 읽는다 → **몬스터 사냥과 오프라인 보상이 같은 seam을 통과**. 버프를 두 번 구현할 필요 없음.

**영구 vs 시간제 분리 (2026-08-02)** — `ExpireSec == 0`(= `SetSource(durationSec <= 0)`)이 영구 판정.

| 소스 | 온라인 사냥 | 오프라인 정산 | 이유 |
|---|:-:|:-:|---|
| **영구** (장비 옵션, 월정액, 계정 특전) | O | **O** | 방치 중에도 실제로 유효한 상태 |
| **시간제** (물약, 이벤트 버프) | O | **X** | 30분 물약이 12시간 방치 전체에 붙으면 "물약 먹고 바로 종료"가 최적 전략이 됨 |

- `GetMesoPct(permanentOnly)` / `GetExpPct` / `GetItemPct` — `true`면 영구 합계만 반환. **필드 추가 없이 기존 `durationSec` 규약을 재사용**했다.
- `Rebuild()`는 전체 합계와 영구 합계를 **같은 순회에서** 누적한다(킬마다 도는 경로라 2회 순회 금지).
- ⚠️ **`SetSource` 호출부가 아직 0개다.** 즉 seam·분리·캐시는 전부 완성됐지만 **소스를 등록하는 주체가 없어 현재 전 플레이어 0%**다. 첫 생산자를 붙일 자리는 §12-D 강화/잠재 UI 작업 시 `GearStatCalcLogic` 재계산 지점에서 `SetSource("Gear", ...)`를 호출하는 것.
- 🔑 **DB 영속화는 일부러 하지 않았다.** `LoadFromDB()`가 전 컴포넌트의 `OnLoadedDataFromDB`를 끝낸 **뒤에** `_OfflineRewardLogic:OnPlayerLoaded`가 불리므로, 영구 소스의 출처(장비/구독)가 자기 `OnLoadedDataFromDB` 안에서 `SetSource`를 다시 부르면 오프라인 정산이 그 값을 본다. 만료 시각까지 저장·복원할 이유가 없고 DataStorage 키만 늘어난다.

### 스테이지 (`StageLogic` / `StageDataLogic` / `PlayerStageProgress`) — 신규
- **StageId = Chapter × 1000 + Sub** (`1-1` → 1001, `2-3` → 2003).
  - 패킹한 이유: **정렬이 보존**되어 "최고 도달 스테이지"가 `math.max` 하나로 끝나고, 테이블 키·CSV 키·DB 필드가 전부 정수 하나가 된다.
  - CSV는 사람이 읽는 `1-1` 형태로 authoring하고 `StageLogic:Parse`가 로드 시 패킹. 화면 표시는 `Format`이 되돌림 — **패킹 표현이 UI로 새지 않는다.**
  - ⚠️ 챕터당 서브 **999개가 상한**. 넘길 일이 있으면 **배포 전에** `StageIdBase`를 올려야 함(이후엔 저장값이 다른 스테이지로 해석됨).
- `StageDataSet.csv`: `Stage,Name,MapId,ExpPerHour,MesoPerHour,Difficulty,BossDifficulty,RewardScale` — **100행(1-1 ~ 10-10)**.
  - **난이도 등급**: 필드 `D = 10 + (S-1) + (챕터-1)` / 중간보스(서브5) `D + 4+(c-1)` / 챕터보스(서브10) `D + 5+2(c-1)`.
    챕터 전환에 `+1`이 더 붙는 이유는 **`이전 필드 < 다음 챕터 첫 필드 < 이전 보스`** 를 만들기 위해서다(1장 `19 < 21 < 24`). 보스를 누적 킬 버프로 겨우 넘긴 캐릭터가 다음 챕터를 그냥 통과하지 못하게 하는 장치.
  - **`RewardScale = D / 10`** — `StageFarmRateLogic:ApplyStageScale`이 집계값에 곱한다.
  - **맵 연결 규약 (2026-08-13)**: 스테이지 : 맵 = **1 : 1**. 맵이 아직 없는 스테이지는 `MapId`를 비우고 `ExpPerHour`/`MesoPerHour` 오버라이드에 설계 수급을 넣는다. 맵을 만들면 `MapId` 채우고 오버라이드 `0` → **자동 집계로 전환, 코드 수정 0줄**.
    현재 **맵 연결 4개**(1-1~1-4 ↔ map01~04) / **데이터만 96개**. 진행도는 `OnMapEnter`로만 오르므로 맵 없는 스테이지는 도달 불가 = **잘못된 보상이 새어나갈 수 없다**.
  - 🔑 **`ExpPerHour`/`MesoPerHour`는 더 이상 수급의 소유자가 아니다 (2026-08-12 변경).** **`0`(정상) = 맵의 몬스터에서 집계**, `>0` = 손으로 고정하는 **오버라이드**. 맵이 아직 없는 스테이지(2-1/2-2)만 값을 갖고 있다.
  - ⚠️ **이 두 필드를 직접 읽지 말 것** — `_StageFarmRateLogic:GetEffectivePerMinute(stageId)`을 거칠 것. 그 메서드가 오버라이드/집계를 결정하는 유일한 지점이고, 필드를 직접 읽으면 집계값을 조용히 건너뛴다.
- `PlayerStageProgress`: `MaxStageId` DB 저장. `EnterStage`/`EnterMap`은 **더 앞선 스테이지일 때만** 최댓값을 올림(되돌아가도 수입이 안 줄어듦).
- ✅ **배선 완료 (2026-08-12)** — `PlayerStageProgress.OnMapEnter(Entity)`가 모든 맵 전환을 받아 `EnterMap`을 호출한다.
  - **포탈이 아니라 플레이어 훅에 단 이유**: 포탈은 맵을 바꾸는 여러 방법 중 하나일 뿐이고, 부활·GM 이동·향후 던전 입장은 `PortalGate`를 거치지 않는다. 호출부 목록은 조용히 낡는다.
  - ⚠️ **`@ExecSpace("ServerOnly")` 필수** — 클라이언트에서는 `OnMapEnter`가 *이미 그 맵에 있던 다른 플레이어*에 대해서도 발화한다.

### 스테이지 분당 수급 (`StageFarmRateLogic`) — 신규 2026-08-12
**"이 스테이지에서 1분 사냥하면 얼마가 나오는가"의 단일 소유자.** 방치 보상의 기준값이다.

```
젠 위치 수 N   = 그 맵의 유효 script.Monster 엔티티 수
분당 처치 수   = Σ (60 / 각 몬스터의 RespawnDelay)     -- 7.5초면 위치당 8
분당 메소/경험치 = Σ (분당 처치 수_i × MesoReward_i / ExpReward_i)
```
- **개수·젠 주기·보상 전부 몬스터마다 자기 값**을 쓴다. 빠른 몹과 느린 몹이 섞여도 합산이 맞고, **어디에도 마리수가 하드코딩돼 있지 않다.**
- 🔴 **집계 제외 3종** — `IsPracticeTarget`(안 죽음) / `IsBoss`(1회성) / `RespawnOn=false`(파괴됨). 빠뜨리면 훈련용 더미가 방치 보상을 만들어내는데 **에러는 안 난다.**
- **집계 시점은 최초 요청 시(지연) + 캐시.** `@Logic`의 `OnBeginPlay`는 맵 엔티티 완료와 순서가 보장되지 않아 부팅 때 세면 조용히 0이 된다. 실제 소비처(로그인 시 정산)는 부팅 한참 뒤라 안전. 런타임에 몬스터를 스폰/제거했으면 `Rebuild()`.
- `ApplyStageScale(stageId, kind, value)`는 **스테이지 배율 seam** — 맵 1개가 여러 스테이지를 뒷받침할 때 곱하는 자리. 현재 pass-through이고 테이블은 `StageMonsterDataSet`(예정)이 채운다.
- `MapId`가 비어 있으면 0 + `log_warning` (조용한 폴백 금지).
- 실측(2026-08-12): 1-1~1-4 각 `spawns=30 killsPerMin=240 meso/min=7200 exp/min=1200`.

### 오프라인 보상 (`OfflineRewardLogic`) — 신규
```
경과시간(마지막 접속~현재, 구간당 24h 상한)
  × 최고 도달 스테이지의 분당 기준값   ← StageFarmRateLogic:GetEffectivePerMinute (2026-08-12 변경)
  × (월정액 0.7 / 일반 0.5)
  × 획득량 버프(RewardCalcLogic seam, isOffline=true → 영구 소스만)
  → PENDING에 누적 저장 → 수령 버튼에서 GrantBundle
```
- 🔑 **기준값이 CSV 수기 상수 → 맵의 몬스터에서 파생으로 바뀌었다 (2026-08-12).** 사냥과 방치가 **같은 데이터**를 읽으므로 몬스터를 재조정하면 둘이 함께 움직인다. 로그에 `base/min exp=1200.0(counted)` 처럼 **기준값과 소스(`counted`/`override`)**를 함께 찍는다 — 지급액이 이상할 때 맵을 볼지 CSV를 볼지 알려준다.
- ⚠️ **60으로 나누는 것은 마지막에.** `elapsed/60`을 먼저 하면 분이 이진 순환소수가 되어 정수여야 할 금액이 미세하게 아래로 떨어지고 `math.floor`가 1을 깎는다(262초 @1200/분이 2619). 현재는 `perMin * elapsed * rate / 60`.
- **로그인 시 1회만 계산해 저장.** 창을 열 때마다 재계산하면 보는 동안 보상이 불어나고 재수령이 가능해진다.
- `LastOnlineSec`는 **주기 저장 때마다 갱신**. 깔끔한 로그아웃에만 찍으면 크래시 시 "마지막 정상 종료 이후" 전체가 오프라인으로 계산된다.
- **미수령 보상이 있으면 새 정산분을 누적한다** (`AddPending`, 2026-08-02). exp/메소/초는 합산, 스테이지·구독 플래그는 최신 구간 값으로 덮어쓴다 — 이 둘은 다구간 합계 위의 **표시용 라벨 1개**일 뿐이고, 실제 지급액에는 각 구간의 스테이지·비율이 이미 반영돼 있다.
- **누적 총량에는 상한을 두지 않는다.** 24h 캡은 **구간별**로 걸리는 것이고(각 구간이 실제 방치 시간이므로), 합계에 캡을 씌우면 "수령을 미루면 손해"라는 결함을 형태만 바꿔 재현하게 된다.
- 로그는 **이번 구간분 + 병합 후 총액**을 함께 찍는다. 두 값이 갈리는 순간이 정확히 누적 규칙이 존재하는 이유다.
- 실측 검증: 2h @1-1 무료 → exp 100 / 메소 3,000 → 미수령 상태로 3h 추가 정산 → **총 exp 250 / 메소 7,500 / 18,000초**. 100h → 24h로 클램프.
- 실측 검증(버프): 영구 +100% / 시간제 +100% 동시 등록 → 온라인 200% / 오프라인 100%, 2h 정산이 exp 200 / 메소 6,000 (300 / 9,000 아님).

### 월정액 (`PlayerSubscription`) — 판별 지점만
- **결제 기능은 미구현.** `IsActive()`가 유일한 질문이고 현재 전원 `false`(= 50%).
- 유료 결제가 붙을 때 **서버에서 구매 검증 후 `Activate(기간)` 한 곳만 호출**하면 되고, `IsActive()`를 읽는 쪽은 손댈 필요 없음.

### 드랍/포탈
- **DropItem**: `MesoAmount` + `ItemId`/`ItemCount`. `HasMeso()`/`HasItem()`.
- **DropPickupLogic** (`@Logic`): Z키 → 반경 2 획득. 아이템은 `ItemFactoryLogic:TryAddItem` 경유(용량/스택/만료 규칙 적용). **인벤 만실이면 드랍을 파괴하지 않고 땅에 남김.**
- **PortalGate / PortalUseComponent**: 이전과 동일 + `BossPortalComponent` 잠금 체크 (위 "보스 포탈 게이트" 참고).

---

## 5. 아직 구현하지 않은 기능

- **스킬의 실제 효과**: 배우고 레벨은 오르지만 **시전·쿨다운·데미지 적용이 없음**. `SkillData`에 `Damage`/`Cooldown`/`MpCost` 컬럼과 `DamageCalcLogic:ApplySkillCoefficient` seam은 준비됨.
- **플레이어 사망/부활**: HP 0에서 멈추기만 함.
- **크리티컬 / 보스 추가 데미지**: `DamageCalcLogic`에 seam만 존재. (단 잠재옵션으로 `CritRate`/`CritDamage`/`BossDamage`가 **굴러가긴 함** — 데미지 공식이 아직 안 읽을 뿐)
- **장비 세트효과**: `GearStatCalcLogic.AccumulateSetOptions`에 seam만 존재. (강화·잠재·추가옵션은 구현 완료)
- **강화/잠재 UI**: 로직만 있고 창이 없음. 현재는 `RequestEnhanceGear` 등 호출로만 동작.
- **월정액 결제**: `PlayerSubscription:Activate()`를 아무도 호출하지 않음 → 전원 50%.
- **MP 시스템**: 실제 MP 없음. `50 + 레벨×10` 파생값이지만 **`PlayerStat:GetMaxMp()/GetMp()` 단일 소유자**를 거치므로
  실제 MP를 넣을 때 **교체 지점은 이 두 메서드 1곳뿐** (예전엔 HUD·스탯창 2곳에 하드코딩돼 있었음).
- **다이아(Type 2) 획득처**: 표시만 됨.
- **퀘스트/상점 UI**: UIManager로 추가 가능하도록 설계만.
- **장비창의 미연동 슬롯 15종**: 반지4·펜던트확장·훈장·뱃지·엠블렘·벨트·포켓·안드로이드·기계심장·이마·눈장식·바지 등. 레이아웃은 완성, `GearCategoryEnum`에 카테고리가 없어 회색/자물쇠 상태 (§9).
- **장비창 캐시/펫/AD 탭**: 레이아웃만. 펫·안드로이드·캐시장비는 데이터 모델 자체가 없다.
- **인벤 설치/기타/캐시 탭**: `ItemCategoryEnum`이 `Gear`/`Usable` 2종뿐이라 항상 빈 목록 (`MatchNothing` 필터).
- **스킬 아이콘 외 실제 직업 2종**: `JobDataSet` 1행뿐 (코드는 대응 완료).
- **실제 스테이지별 보스 라운드**: 현재 BossMap01 + 거대버섯 1개는 **테스트용**. 5~10스테이지마다의 실제 보스맵/보스 몬스터/`BossKey` 배치는 아직 안 만듦 — §4 "보스 포탈 게이트" 패턴 그대로 재사용하면 됨.
- **획득량 옵션 (메소/경험치/아이템)**: `RewardCalcLogic`의 3개 seam + `PlayerRateBonus`의 영구/시간제 분리까지 완성됐으나 **`SetSource`를 부르는 곳이 0개**라 실동작은 전원 0%. 장비 옵션/월정액/물약 중 무엇이든 **첫 생산자 1곳**만 붙이면 사냥·오프라인 양쪽이 동시에 굴러간다.

---

## 6. 앞으로 구현 순서

> 🔴 **이 문서는 더 이상 개발 순서를 소유하지 않는다.**
> 로드맵과 우선순위는 **[`Docs/MapleStageRPG-M1-GDD.md`](Docs/MapleStageRPG-M1-GDD.md) §6**이 단일 소유자다.
> 진행 중인 Phase의 태스크별 상세·검증 기준은 `Docs/MapleStageRPG-M1-Phase0.md`.
>
> 예전에는 여기 §6과 §12가 각각 순서를 주장해 **두 문서가 서로 다른 다음 작업을 가리키는** 상태였다.
> 새 세션은 GDD를 먼저 읽고, 이 문서는 "지금 어떻게 구현돼 있는가"를 확인할 때만 볼 것.

**현재 지점**: M1 Phase 0 — T1·T2·T3·T5·T6·T7 완료 / **T4(스테이지 100개 + 수급 곡선)만 남음**.

### 남은 리팩터링 후보 (2026-07-27 감사에서 식별, 미착수)

기능 작업이 아니라 **다음 기능을 싸게 만들기 위한** 정리. 급하지 않으나 해당 영역을 건드릴 때 같이 하면 좋음.

| # | 항목 | 왜 |
|:-:|---|---|
| 1 | **`SfxLogic` 신설** — `Preload(ruid)` / `PlayTo(ruid, vol, playerEntity)` | 사운드 프리로드+재생 보일러플레이트가 `PlayerAttack`·`PlayerHitHandler`·`MonsterSfx`·`DropPickupLogic` **4벌**로 복사돼 있음. `MonsterSfx:PlayToUser`는 이미 만든 헬퍼인데 나머지 2곳이 인라인 재구현. **마스터 볼륨·음소거 설정을 넣을 자리가 현재 없음** |
| 2 | **`_ComponentName` 상수 Logic** | `GetComponent("script.XXX")` 문자열이 14곳. 오타 시 nil 반환 → 무증상 실패. `_UIWindowId`로 이미 한 번 푼 것과 같은 문제 |
| 3 | **상태명 상수화** (`"DEAD"` / `"IDLE"`) | `Monster.mlua` 2곳 하드코딩. 오타 시 `[LEA-3005]` |
| 4 | **`_UITheme` 팔레트 Logic** | `SkillWindow`에 `Color(...)` 리터럴 6개 인라인(탭 활성/비활성, 행 선택, 습득버튼 활/비활). 두 번째 창이 같은 팔레트를 쓰는 순간 복사됨 |
| 5 | **`PlayerSkill.SkillLevels` → `SyncTable<string, number>` 검토** | 현재 plain table이라 `SyncInitSkills`/`SyncSkillLevel` RPC + Serialize/Deserialize 왕복을 손으로 구현 중. MSW의 `SyncTable`을 쓰면 전부 사라짐. **단 DB 저장 포맷이 바뀌므로 마이그레이션 필요** — 저장 데이터가 쌓이기 전에 결정할수록 쌈 |
| 6 | **`Monster` 책임 분리 검토** | `IsBoss` / `IsPracticeTarget` / `RespawnOn` 세 개의 동작 스위치가 한 컴포넌트에 있음. 지금은 감당 가능하나 보스 패턴이 늘면 재검토 |
| ~~7~~ | ~~**`PlayerDataRegistry` 도입**~~ → ✅ **완료 2026-08-12** | 영속 컴포넌트 목록이 4개 블록 → 1곳으로. 상세는 §4 "저장 시스템 3단계 — 레지스트리" |
| 8 | **`PlayerInventory` 분리** (사용자가 **명시적으로 연기**) | 메서드/핸들러 **62개**. 서버 로직 + 클라 미러 + 직렬화 + 이벤트 발송이 한 파일. 3분할 후보. **위와 같은 시점에 진행** |

> ⚠️ 8번은 2026-08-01 아키텍처 분석에서 식별됐고, 사용자가 "장비와 저장 시스템이 안정된 후 진행"으로 명시적으로 미뤘다. 임의로 착수하지 말 것. (7번은 신규 영속 컴포넌트 3종이 들어오기 직전인 2026-08-12에 사용자 승인 하에 완료)

---

## 7. 현재 알려진 버그 / 이슈

### 🟡 `[LWA-3048] DuplicateComponent` 경고 (동작 영향 없음)
- **증상**: `"엔티티에 'PlayerStat'이 이미 존재하지만 'PlayerSkill'가 추가됐습니다. 향후 추가되지 않도록 변경될 예정입니다."`
- **확인**: 런타임 조회로 **두 컴포넌트 모두 정상 동작** 확인 (`PlayerStat AP/Str합계`, `PlayerSkill SP/스킬레벨` 전부 정상).
- **리스크**: 메시지대로 MSW가 향후 이 방식을 막으면 스크립트 컴포넌트 부착 방법을 바꿔야 함. 현재는 무해.

### ✅ "map04 발판 0개" — 사실이 아니었음 (2026-08-12 정정)
- 이 문서는 오랫동안 "map04 지형 없음 → 무한 낙하"를 **유일한 진행 차단 요소**로 기술했으나, `MapBuilder.getFootholds()` 실측 결과 **발판 42개**가 존재한다 (x −9.85~12.55, y −0.02).
- 몬스터 30개를 배치해 정상 착지·순찰까지 확인. 언젠가 지형이 만들어졌는데 문서가 갱신되지 않은 케이스.
- **교훈**: "차단 요소"로 적힌 항목일수록 실측으로 재확인할 것. 이 한 줄 때문에 map04 관련 작업이 계속 미뤄지고 있었다.

### 🔴 밸런스 — 레벨 곡선 vs 스테이지 수급 (T4에서 재설계 예정)
- ✅ **2026-08-13 재설계 완료** — 레벨 곡선 `727×L²`(§4) + 스테이지 100행 난이도/보상 곡선. 진행 역전 해소, 방치 50%로 100레벨 = 60일.
- 🟡 **단 하나 미측정: 실효율 계수.**
  분당 처치 수 `젠 위치 × 8`은 **"젠되자마자 즉시 처치"를 가정한 이론 최대치**다. 실제 사냥 효율을 재지 않았으므로 **방치 50%가 실제 사냥 대비 몇 %인지 모른다** — 방치가 사냥보다 유리해질 수도 있다.
  → **측정 방법**: 인게임에서 1분간 실제로 사냥해 처치 수를 센다. 그 수 ÷ 240 이 실효율이고, 그 값으로 곡선 계수만 조정하면 된다(구조 변경 없음).

### ✅ GM 도구가 전 플레이어에게 열려 있던 문제 (해결됨 — 2026-08-01)
- **증상**: `AdminLogic:IsAdmin`이 `log_error` 한 줄만 남기고 **무조건 `true`** 반환.
  `GMInventoryToolLogic`의 아이템 생성/삭제/대량 장착이 published 월드에서 **누구나 호출 가능**한 상태였음.
- **수정**: `allowed = (ProfileCode가 AdminProfileCodes에 있음) OR (Maker 플레이 중)`.
  - **fail-closed** — "published면 거부"의 부정형이 아니라 허용목록 긍정형이라, 환경 판정이 오작동해도 운영에서 권한이 열리는 방향으로는 실패하지 않는다(에디터에서 GM이 막히는 쪽으로 실패 → 즉시 눈에 띔).
  - `UserId`가 아니라 **`ProfileCode`**(계정 고정)로 판정. UserId는 세션마다 바뀜.
  - 거부 시 `[AdminLogic] GM request denied. ProfileCode='...'` 로그 → **한 번 접속해 코드를 복사해 `AdminProfileCodes`에 넣으면 됨.**
  - 시그니처 무변경이라 `GMInventoryToolLogic` 3개 호출부 수정 0줄.

### ✅ 10레벨에서 레벨업이 안 되던 문제 (해결됨 — 2026-08-01)
- **증상**: 경험치 `100/100`인데 10레벨에서 안 오름.
- **조사**: 레벨업 조건은 **이미 "이상(≥)"으로 정상**이었다 — `FindCurrentLevel`의 `AccumulatedExp <= accExp`.
- **진짜 원인**: `10BasicStatDataSet.csv`에 **Level 1~10, 10행밖에 없었음.**
  `GetJobMaxLevel` = `#statDataList` = 10 → `AddExp`가 `math.min(prevExp+exp, maxAccExp=730)`으로 클램프하고
  `if prevExp == nextExp then return end`에서 즉시 반환. **경험치가 1도 안 들어가던 상태.**
- **수정**: CSV를 200행으로 확장(코드 무수정). CSV만 늘렸는데 accExp 730이 곧바로 11레벨로 재해석됨 — 진단이 그대로 증명됨.
- ⚠️ **로더가 `level ~= i`면 로드를 통째로 실패**시킨다. 레벨을 늘릴 땐 **1부터 빈 번호 없이 순서대로**.

### ✅ 저장 신뢰성 결함 6종 (해결됨 — 2026-08-01)
- 페이징 에러 무시 / 로그아웃·주기 저장 반환값 미검사 / 로드 실패 시 재시도 불가 / 빈 저장 발사 / 60초 주기 / `IsSaveDB` 미해제(또는 조기 해제). 상세는 §4 "저장 시스템" 참고.

### ✅ 오프라인 보상 결함 5종 (해결됨 — 2026-08-02)

`project_status.md`를 읽고 오프라인 보상 영역을 코드와 대조하다 발견. 전부 실기 검증 완료.

**1. 미수령 보상이 있으면 그 이후 오프라인 시간이 통째로 소멸** 🔴
- `OnPlayerLoaded`가 `HasPending()`이면 로그만 남기고 early-return. 주석은 "이미 그 시점까지 정산됐다"고 했지만 **정산이 생성된 그 로그인에만** 참이었다. 보상을 적립해두고 수령하지 않은 채 로그아웃 → 10시간 뒤 재접속하면 그 10시간이 계산조차 되지 않았다. **수령을 미룰수록 손해가 누적**.
- 수정: early-return 제거 + `SetPending` → `AddPending`(누적). §4 참고.
- 실측: 2h(100/3000) → 미수령 상태로 3h 추가 → 총 250 / 7,500 / 18,000초.

**2. 획득량 버프가 오프라인에 구조적으로 적용 불가** 🔴
- `OnPlayerLoaded`가 `ApplyExpRateBonus`/`ApplyMesoRateBonus`를 타지만, `PlayerRateBonus.Sources`는 비영속 + **`SetSource` 호출부 0개** → 언제나 pass-through. 문서의 "버프 반영 ✅"는 성립하지 않는 상태였다.
- 수정: 영구/시간제 소스 분리 + 3개 seam에 `isOffline` 관통. **생산자가 생기는 순간 오프라인에도 자동 적용**되고, 시간제 버프가 방치 전체에 붙는 악용은 원천 차단.
- ⚠️ 생산자는 여전히 없으므로 **현재 실동작 변화는 0**. §4 / §5 참고.

**3. `PendingSubscribed`가 DB에 저장되지 않아 70% 보상이 50%로 표시** 🔴
- `SaveToDB`/`OnLoadedDataFromDB`가 `LO/PE/PM/PS/PT` 5개만 다루고 구독 플래그를 누락. 월정액 유저가 수령 전에 종료 → 재접속 시 `PendingSubscribed`가 기본값 `false` → 창이 "일반 50%"로 표시. `Refresh()`의 주석이 *"실제로 적립된 시점의 비율을 보여준다"*고 명시한 것과 정반대로 동작했다.
- 수정: DB 키 `"PB"` 추가(1/0 저장 — 다른 필드와 같은 `tonumber`/`math.tointeger` 형태 유지).
- 실측: 저장 → stop/play 재로그인 → `sub=true`, 창 텍스트 `월정액 적용  70%`.

**4. `ClaimFor`가 `GrantBundle` 반환값을 버림** 🟡
- 지급 실패해도 무조건 `ClearPending()`. 만렙 EXP 실패는 의도된 설계지만, **메소 지급 실패도 똑같이 전액 소멸**하면서 로그 한 줄 없었다.
- 수정: 반환값을 받아 `false`면 exp/메소 금액을 포함한 `log_warning`. 기록이 지워지는 이상 **로그가 없으면 곧 조용한 유실**이라는 게 이유. `ClearPending()` 자체는 재수령 방지를 위해 유지.

**5. `GetOfflineSeconds` 시그니처가 프로젝트 자체 규칙 위반** 🟡
- `method integer GetOfflineSeconds(PlayerOfflineReward offline)` — §8의 *"사용자 `@Component` 타입은 메서드 파라미터/반환 타입으로 못 씀(`LEA-1118`/`LEA-4002`)"* 위반. 전 코드베이스에서 **이 한 곳만** 위반이었고 나머지는 전부 `@Struct`(합법)였다.
- 수정: `any` + 본문 `---@type PlayerOfflineReward`. 호출부 수정 0곳.

> 검토했으나 **넣지 않은 것**: "`MinOfflineSeconds` 미만 자투리 시간 보존". `StampOnline()` 생략 1줄이면 될 것 같지만, `PlayerDBManager`가 **300초 주기 저장마다 `StampOnlineIfPresent()`를 호출**해 커서를 now로 밀기 때문에 의도대로 동작하지 않는다. 제대로 하려면 `CarryOverSeconds` 별도 필드가 필요한데 1-1 기준 60초 = exp 0.8이라 가치가 없다.

### ✅ 오프라인 보상 수령 로그가 `meso=0`으로 찍히던 문제 (해결됨 — 2026-08-01)
- `ClearPending()` 이후에 `offline.PendingMeso`를 읽어 로그만 잘못 나옴. 실제 지급은 정상이었음. 스냅샷 후 로깅으로 수정.

### 🟢 밸런스 (실측 2026-07-27, 메소 축소 이전 값 기준)
- `STR 15 (4+11) / DEX 9 (4+5) / INT 4 / LUK 6 (4+2) / 스탯공격력 31`
- 장비 합산: `Str+11 Dex+5 Luk+2 Atk+26`, `BaseAtk 5`
- 달팽이 HP 500 기준 여전히 10방 이상 — 조정 여지 있음.

### 🟢 무해한 경고
- `[LWA-3019]` Snail StateComponent Legacy → Pattern A에서 정상. 거슬리면 `StateComponent.IsLegacy=false`.
- 빌드 로그 `LIA 1113/1114/1115` info → 정적 분석 false positive (`_RewardCalcLogic`, `_BossPortalRegistryLogic` 등 새 `@Logic` 참조에서도 동일하게 발생, 무해).
- `ui_lint` `L007`(버튼 88px 미만) — 스탯창 `+`(44px)·닫기(52px), 스킬창 `+`(38px), 월드맵 닫기(38px)/포인트(20px). 행 높이상 불가피. 모바일 대응 시 재검토.

### ✅ 드랍 메소 중복 지급 (해결됨 — 2026-07-27, 리팩터링 중 발견)
- **증상**: 메소 + 아이템을 함께 든 드랍을 **인벤토리 만실** 상태에서 Z로 먹으면, 메소는 지급되는데 아이템 실패로 드랍이 땅에 남고,
  다시 Z를 누를 때마다 **같은 메소가 반복 지급**됐음.
- **원인**: `DropPickupLogic`이 메소를 먼저 지급한 뒤 아이템 실패 시 `return`했는데, 남은 드랍의 `MesoAmount`를 비우지 않았음.
- **수정**: 메소 지급 직후 `drop.MesoAmount = 0` 처리. 살아남은 드랍은 아이템만 들고 있게 됨.

### ✅ 드랍 획득 서버 권위 구멍 + RPC 폭증 (해결됨 — 2026-07-27)
- **증상 1(권위)**: 서버의 `RequestPickup`이 **거리를 재검증하지 않아**, 클라가 맵 반대편 드랍 id를 보내도 그대로 지급됐음.
- **증상 2(성능)**: 클라가 반경 스캔 후 **드랍 1개당 RPC 1회**를 쐈음 (화면에 10개면 왕복 10회).
- **수정**: 클라는 `RequestPickupNearby()` 1회만 전송. 서버가 `senderUserId`로 플레이어를 해석하고 자기 맵을 스캔해 지급.
  획득 사운드도 드랍당 1회 → **Z 1회당 1회**로 바뀜.

### ✅ 플레이어 피격 데미지 2배 버그 (해결됨 — 2026-07-27)
- **증상**: 달팽이 접촉 시 데미지 이펙트/스크립트 로그는 `-5`인데 실제 HP는 `-10`씩 감소.
- **원인**: `PlayerComponent.Hp`는 `HitEvent` 발생 시 **엔진이 자동으로도 차감**하는데, `PlayerHitHandler.mlua`가 **똑같은 값을 한 번 더** 수동 차감하고 있었음 (중복). 서버 로그(수동 차감 직후 값)와 클라이언트 화면(최종 동기화 값)이 항상 정확히 `damage`만큼 차이나는 것으로 확인.
- **수정**: `PlayerHitHandler`에서 `pc.Hp -= damage` 코드를 제거, 사운드/로그만 남김 (HP 차감은 엔진 자동 동작에 위임).
- **교훈**: 몬스터(`Monster.Hp`, 커스텀 `@Sync` 필드)는 엔진이 모르는 필드라 수동 차감이 맞지만, **`PlayerComponent.Hp`는 네이티브 필드라 엔진이 `HitEvent`에 자동으로 반영함** — 수동으로 또 차감하면 안 됨.

### ✅ UI 버튼 클릭 불가 (해결됨 — 2026-07-27 확인)
- 원인은 각 창 루트 `CanvasGroupComponent.BlocksRaycasts = false`였고, `UIManager.Register`에서 `true` 강제하는 수정이 적용돼 있었음.
- **이번 세션에서 실제 UI 클릭이 동작하는 로그를 관측** (스킬창 `+` 버튼 → `PlayerSkill.RequestLearnSkill` 호출 → 습득 처리). `ButtonClickEvent`가 정상 발화하므로 수정이 유효.
- 다만 자동 검증 수단은 여전히 없음(§8 "검증 한계") — 전 창 버튼 전수 확인은 사용자 실측 권장.

### ✅ 인벤토리가 HUD/스탯창 뒤에 그려짐 (해결됨 — 2026-07-27)
- **원인 2가지**:
  1. **런타임 스폰된 UIGroup은 UIGroup z-정렬에 참여하지 못함.** `SpawnByModelId`로 만든 인벤토리는 `GroupOrder`/`GroupType`을 뭘로 줘도 authored `.ui` 그룹 뒤에 그려짐.
  2. **`GroupOrder`는 런타임 렌더 순서를 결정하지 않음.** 공식 문서 표현대로 "UIGroup **edit window**에서의 레이어 순서". 실제 순서는 **`/ui` 아래 형제(sibling) 순서**(뒤쪽 형제가 앞).
- **수정**:
  - `UIInventory.model`(98 엔티티)을 **`ui/Inventory.ui`로 변환** — 값 3188개 전수 일치 검증.
  - `InventoryUILogic`은 스폰 대신 `_UIManager:Toggle`만 호출.
  - `UIManager.BringToFront`에 **`_UILogic:SetSiblingIndex`** 추가 (기존 `GroupOrder` 대입은 사실상 무동작이었음).
- **검증**: 인벤 앞/뒤, 나중에 연 창이 앞으로, ESC 순차 닫힘 전부 확인.

### ✅ 기본 장비 지급 실패 (해결됨 — 2026-07-25)
- `InventoryUILogic:WaitForInventoryReady` + `PlayerInventory:EnsureDefaultGear`(멱등) + 실패 로그에 에러코드 포함.

### ✅ 스탯 포인트가 저장되지 않던 문제 (해결됨 — 2026-07-27)
- `PlayerDBManager`의 저장/로드 배치에 **`PlayerStat`이 누락**돼 있어 AP·배분 스탯이 매 세션 초기화되고 있었음. `PlayerSkill` 등록과 함께 추가.

### ✅ 월드맵 UI가 인벤토리와 함께 열리고 닫히던 문제 (해결됨 — 2026-07-27)
- 원인: 월드맵 프리셋이 `ui/Inventory.ui` 내부에 인벤토리 Panel과 형제 엔티티로 잘못 들어있었음 — Inventory 창 Enable을 껐다 켜면 월드맵도 같이 영향받는 구조.
- 수정: 독립 `ui/WorldMap.ui`(자체 root UIGroup)로 분리, `WorldMap.mlua`(`@Logic`)가 UIManager에 별도 등록. M키로 인벤토리와 완전히 무관하게 토글.

### ✅ 보스 처치 후 재접속하면 보스룸 재입장 가능하던 문제 (해결됨 — 2026-07-27)
- 원인: 보스 게이트 상태(`BossPortalComponent.IsLocked` 등)가 맵 엔티티의 런타임 `@Sync` 프로퍼티일 뿐이라 월드/세션이 재시작되면 기본값(잠김/열림)으로 리셋됨.
- 수정: `PlayerBossProgress`(플레이어 부착, DB 저장) + `BossPortalRegistryLogic`(`BossKey`→포탈 조회) 추가. 로그인 시 저장된 클리어 기록을 `ForceUnlockedState()`로 즉시 재현.

---

## 8. 설계 원칙

### 공통
- **재사용성 최우선**: 몬스터별로 달라지는 값(HP/데미지/보상/사운드/AI)은 컴포넌트 프로퍼티 + `.model` 값으로 분리. 로직은 공용 1벌.
- **서버 권위**: 데미지/HP/스탯분배/스킬습득/보상/보스게이트는 `@ExecSpace("ServerOnly")`. 입력·UI·사운드는 클라이언트.
- **단일 소유자 원칙**: 같은 계산이 두 곳에 있으면 안 됨.

  | 대상 | 소유자 |
  |---|---|
  | 데미지 | `DamageCalcLogic` |
  | 보상 수치 | `RewardCalcLogic` |
  | 장비 옵션 | `GearStatCalcLogic` |
  | 아이템 효과 | `ItemUseLogic` |
  | 창 관리 · **토글 키** · **이벤트 수명** | `UIManager` |
  | 보스 게이트 상태 | `BossPortalComponent` |
  | **플레이어 조회 (활성 직업 / 동기화 완료 여부)** | **`PlayerLookupLogic`** |
  | **MP 파생값** | **`PlayerStat:GetMaxMp()/GetMp()`** |
  | **지급 (경험치/재화/아이템)** | **`PlayerRewardLogic`** |
  | **획득량 버프** | **`PlayerRateBonus` → `RewardCalcLogic` 3개 seam** (영구/시간제 판정도 여기 1곳) |
  | **스테이지 식별/표기** | **`StageLogic`** (패킹·포맷·파싱) |
  | **GM 권한** | **`AdminLogic:IsAdmin`** (서버) / `IsAdminLocalPlayer`(UI 표시용) |

- **검증 규칙을 클라·서버가 공유**: 예) `PlayerSkill:CanLearnSkill`을 UI 회색 처리와 서버 거부에 동시 사용 → 규칙 드리프트 방지.
- **매직넘버 금지**: 창 ID → `_UIWindowId`, 재화 타입 → `_ResourceTypeEnum`, 직업 → `_PlayerLookupLogic:GetActiveJob()`, 보스 게이트 → `BossKey` 문자열(레지스트리 조회, UUID 하드코딩 금지).
- **프레임 경로에는 더티 체크를 반드시 둘 것**: 상시 표시 HUD(`UIMyInfo`)가 매 프레임 전체 재계산을 하고 있었음
  (데이터셋 조회 2회 + JobData 조회 + Vector2 3개 + `string.format` 4개 / 프레임).
  **바뀔 때만 그리기** — 값 변화 이벤트가 있으면 그것을 쓰고, 없으면(HP처럼) 폴링하되 직전 값과 비교할 것.
- **조용한 폴백 금지**: 문자열 스위치(`MonsterAI.Behavior` 등)는 인식 못 한 값에 `log_warning`을 남길 것.
  무증상 폴백은 오타와 "의도한 기본값"을 구분할 수 없게 만듦.

### MSW 기술적 교훈 (재발 방지)
- **`PlayerComponent.Hp`는 네이티브라 엔진이 `HitEvent`에 자동으로 차감함** — 커스텀 몬스터 `Hp`(엔진이 모르는 필드)와 달리, 플레이어 HP를 스크립트에서 또 차감하면 2배 데미지가 됨. (2026-07-27 발견, §7 참고)
- **`Monster`의 리스폰 타이머는 병렬이다** — `Dead()`가 `CorpseDuration`(시체 숨김)과 `RespawnDelay`(부활) **두 타이머를 동시에** 건다. 순차로 오해하기 쉽지만 **재젠 간격 = `RespawnDelay` 단독**이고 합산되지 않는다.
  - 🔴 `CorpseDuration > RespawnDelay`가 되면 "부활 → 그 다음 숨김" 순서가 되어 **살아있는데 안 보이는** 상태가 된다. `RespawnDelay`를 `CorpseDuration`(기본 1.2초) 밑으로 내리지 말 것.
- **`OnMapEnter`는 클라이언트에서 남의 입장에도 발화한다** — *이미 그 맵에 있던 다른 플레이어*에 대해서도 불린다. 플레이어 개인 상태를 갱신하는 용도라면 반드시 `@ExecSpace("ServerOnly")`.
- **`_TeleportService`에 `TeleportToMap`은 없다** — `TeleportToMapPosition(entity, Vector3, mapName)` / `TeleportToEntity` / `TeleportToEntityPath`. 없는 이름을 부르면 `[LEA-2011] AttemptToCall`.
- **부동소수점: 나눗셈은 마지막에** — `x/60`을 먼저 하면 순환소수가 되어 정수여야 할 결과가 미세하게 아래로 떨어지고 `math.floor`가 1을 깎는다. 정산·보상처럼 floor를 거치는 식은 곱셈을 먼저, 나눗셈을 마지막에.
- **`Entity` vs `EntityRef`**: 참조 대상이 **다른 맵**에 있을 수 있으면(예: 보스 포탈 ↔ 보스룸 입구) 반드시 `EntityRef` 사용. `Entity`는 맵 전환 시 신뢰 불가.
- **월드 부팅 순서**: Static Room의 모든 맵 엔티티는 플레이어 접속 **이전에** 전부 `OnBeginPlay` 완료 — 이 특성을 이용해 "포탈이 자기 자신을 전역 레지스트리(`@Logic`)에 등록 → 나중에 로그인하는 플레이어가 조회" 패턴이 항상 안전하게 성립.
- **mlua 타입 ↔ 빌더 typeKey**: `integer` → `long`, `number` → `double`. (`int`/`float`는 `LWA 4012`로 무시됨)
- **UIGroup z-order**: `GroupOrder`는 **에디터 전용**. 런타임 순서는 `/ui` 형제 순서이며 **`_UILogic:SetSiblingIndex`(ClientOnly)로만 제어**.
  (`UI/WindowFocusManager.mlua`가 이 잘못된 `GroupOrder` 방식의 잔재 — 호출부 0개의 DEAD CODE이며 파일 상단에 경고 배너가 있음. 절대 참고하지 말 것.)
- **엔진 enum을 테이블 키로 쓰지 말 것**: `KeyboardKey.S` 같은 값이 저장할 때와 조회할 때 같은 키로 해시된다는 보장이 없음.
  `UIManager.toggleKeys`가 배열 + `==` 비교인 이유 — 해시 조회로 만들면 단축키가 **에러 없이 그냥 안 먹는다**.
- **런타임 스폰 UIGroup은 z-정렬 불가** — 창은 반드시 authored `.ui`로 만들 것.
- **같은 UIGroup 안에 서로 다른 창을 형제로 두지 말 것** — 부모 그룹 Enable 토글에 함께 끌려다님(월드맵/인벤토리 사고 사례, §7 참고). 창 하나 = 독립 root UIGroup 하나.
- **`.ui` 루트가 `DefaultShow=false`면 그룹 내부 스크립트의 `OnBeginPlay`가 안 돎.**
  컨트롤러가 그룹 **안**에 있으면(`@Component`) `DefaultShow=true`로 두고, `UIManager.Register`가 즉시 `Enable=false`로 내리게 할 것. 컨트롤러가 `@Logic`이면 `false`여도 무방.
- **`top-*` 앵커는 자동 pivot이 상단** → `pos.y`는 중심이 아니라 **상단 모서리** 오프셋.
- 🔴 **UI는 top 앵커에서도 +Y가 위쪽이다.** `top-center` + `pos:[0, 108]`은 "위에서 108 아래"가 아니라 **상단 밖 108 위**다.
  `OfflineReward.ui` 첫 빌드에서 4개 엔티티가 캔버스 밖으로 나가 `ui_lint L013`으로 잡혔다.
  → **가급적 `middle-center` + 부모 중심 기준 오프셋**으로 짜고 산술을 주석에 남길 것. 앵커 해석에 의존하지 않는 게 안전하다.
- **`ui_lint`는 `write()`에서 자동 실행되며 error가 있으면 예외를 던진다** — 파일은 디스크에 남지만 빌드는 실패로 취급. 경고는 통과.
- 🔴 **기존 `.ui`를 재작업할 땐 새로 만들지 말고 `UIBuilder.load()` 후 patch할 것.** UIBuilder의 `text()` / `button()` / `panel({text:...})`는 **`TextGUIRendererComponent`**를 만드는데, 이 프로젝트의 UI 스크립트는 전부 **`.TextComponent`**를 읽는다(`UIInventory`, `UIInventoryTab`, `UIEquipPopup`, `UIUsePopup`, `UIEquippedGearGridCell`…).
  - 증상: `[LEA-2007] AttemptToIndex : 'textTitle'은 nil입니다` — 빌드 에러 0, 런타임에서만 터진다.
  - 2026-08-02에 `Inventory.ui`를 처음부터 다시 만들었다가 이것 + 루트 `script.UIInventory` 미부착 + 탭의 `Background/Icon`·`Background/UIText` 자식 구조 소실로 창이 통째로 안 떴다. `git checkout -- ui/Inventory.ui`로 되돌리고 patch 방식으로 다시 했다.
  - 불가피하게 새로 만들어야 하면, **정상 동작하는 엔티티에서 `getComponent(path, "MOD.Core.TextComponent")`로 딕셔너리를 읽어 `upsertComponent`로 복제**할 것(장비창 팝업을 이 방법으로 고쳤다). `TextGUIRendererComponent`는 `removeComponent`로 지운다.
- **`.ui` 루트에 컨트롤러 스크립트가 있는지 확인할 것.** `UIManager.Open`이 `no window registered as '...'`를 뱉으면 `Register`를 부르는 `@Component`가 그룹에 안 붙어 있는 것이다(빌더로 재생성하면 잘 빠뜨린다).
- **`Global/*.model`은 `ModelBuilder.read`/`snapshot` 전용**이 공식 라우팅이다. `DefaultPlayer.model`만 이 프로젝트의 명시적 예외이고, **커밋 상태에서만** 손댈 것.
- **`Entity:AddComponent`는 `ControlOnly`** — 플레이어 엔티티에 서버에서 런타임 부착하는 용도로는 신뢰할 수 없다. 컴포넌트는 `.model`에 붙일 것.
- **`BatchSetAndWait`의 두 번째 반환값은 `List<string>`**(Lua table 아님). `#`이나 `ipairs`를 바로 못 쓴다 → `:ToTable()` 필요.
- **DataStorage는 과금 대상** — `OnUpdate`/짧은 타이머 금지, 여러 키는 `Batch*`, **안 바뀌었으면 안 쓰기**(더티 플래그). 상세 규칙은 `msw-scripting/references/datastorage.md`.
- **`SpriteGUIRendererComponent.ImageRUID`는 `DataRef`** — 런타임은 `DataRef(ruid)`, `.ui`/`.model` JSON은 `{DataId: ruid}`. (`SpriteRendererComponent.SpriteRUID`는 그냥 문자열)
- **`UserDataSet:GetColumn`은 없는 컬럼에 `nil`이 아니라 `[LEA-3011]` 예외를 던짐** → 컬럼 존재 확인은 `ds.Columns`(헤더 목록)를 읽을 것.
- **사용자 `@Component` 타입은 메서드 파라미터/반환 타입으로 못 씀** (`LEA-1118`/`LEA-4002`) → `any` + `---@type` 주석. (단, 이 주석 자체는 안전 — 한 번은 "일시적 stale 컴파일"로 오인해 혼동했음, 새 타입 파일 생성 직후 1회 재-refresh로 해소됨)
- **`handler`는 예약어** — 지역변수/테이블 키로 쓰면 파서 에러.
- **`CanvasGroup.BlocksRaycasts=false`** → 그룹 전체 클릭 통과.
- **`GroupType` 런타임 변경 금지** (입력 등록 깨짐).
- **`SpawnByModelId`**: 자식 `OnBeginPlay`까지 동기 실행.
- **`PortalComponent`(네이티브)** 는 접촉 자동 이동만 → 키 입력 이동은 `TriggerComponent` + 커스텀.
- **`.map` 엔티티의 `TargetPortal`(EntityRef) 컴포넌트 오버라이드는 `{EntityId, IsRelative, Version2, tempEntityId}` 전체 형태로 지정** — `EntityId`만 부분 지정하지 말고 기존 정상 동작 포탈의 형태를 그대로 복제할 것.
- **검증 한계**: MCP 마우스/키보드는 엔진 관리 UI 버튼을 못 누름, 그리고 `maker_logs`가 짧은 시간 내 동일 문자열 로그를 콘솔에서 접어버리는(collapse) 것으로 보이는 현상 관측 — 로그 텍스트만으로 "몇 번 호출됐는지" 단정하지 말고, 화면 실측(스크린샷)이나 사용자 확인과 교차검증할 것.

---

## 9. UI 시스템 구조

### 핵심: UIManager (`RootDesk/MyDesk/UI/UIManager.mlua`, `@Logic`)
모든 창의 **창틀 동작(열기/닫기/토글/최상단/X/ESC)** 을 일원화. 각 창은 **내용 로직만** 보유.

| 메서드 | 역할 |
|---|---|
| `Register(id, groupEntity, {onOpen, onClose})` | 창 등록. `BlocksRaycasts=true` 보장, `Enable=false`로 시작 |
| `BindCloseButton(id, buttonEntity)` | X 버튼 → `Close(id)`. 내부적으로 `Track` 경유 |
| **`BindToggleKey(id, key, guard)`** | **단축키 등록.** `guard`는 선택(무인자 함수, `false` 반환 시 토글 무시) |
| **`Track(owner, targetEntity, evtType, fn)`** | **이벤트 연결 + 소유자별 기억.** `owner`는 `_UIWindowId` 상수 |
| **`ReleaseAll(owner)`** | **해당 창이 Track한 모든 이벤트 일괄 해제.** `OnEndPlay`에서 1줄 |
| `Open / Close / Toggle / BringToFront(id)` | 열 때 항상 최상단 |
| `CloseTop()` | ESC로 최상단 창 닫기 |
| `IsOpen(id)` | 상태 조회 |

**입력 구독은 UIManager 하나뿐**: `KeyDownEvent` 구독은 UIManager가 1개만 갖고, ESC + 등록된 모든 단축키를 여기서 분배한다.
각 창이 자기 `KeyDownEvent` 구독 + `OnKeyDown` + `OnEndPlay` 해제를 따로 갖던 방식은 폐기됨 (창마다 같은 15줄 복사 + 키 목록을 한눈에 볼 파일이 없었음).

**z-order 실제 동작**: `BringToFront`가 `_UILogic:SetSiblingIndex(transform, 1000000)`로 형제 목록 맨 뒤로 이동시킴. (`GroupOrder`도 같이 갱신하지만 이는 **에디터 표시용**)

**창 ID**: 반드시 `_UIWindowId.Stat` / `.Skill` / `.Inventory` / `.WorldMap` 상수 사용. `UIManager.Open`은 미등록 id에 `log_error`.

**새 창 추가** (이 4줄이 전부 — 키 구독·핸들러 목록·해제 루프를 직접 만들지 말 것):
```lua
-- OnBeginPlay
_UIManager:Register(_UIWindowId.Quest, self.questGroup, { onOpen = function() self:Refresh() end })
_UIManager:BindCloseButton(_UIWindowId.Quest, self.btnClose.Entity)
_UIManager:BindToggleKey(_UIWindowId.Quest, KeyboardKey.Q, nil)   -- guard 필요하면 3번째 인자에
_UIManager:Track(_UIWindowId.Quest, someButton.Entity, ButtonClickEvent, function() self:OnClick() end)

-- OnEndPlay
_UIManager:ReleaseAll(_UIWindowId.Quest)
```

> 데이터 동기화 전에 열리면 0이 보이는 창은 `guard`를 쓸 것:
> ```lua
> _UIManager:BindToggleKey(_UIWindowId.Quest, KeyboardKey.Q, function()
>     return _PlayerLookupLogic:IsJobReady(_UserService.LocalPlayer)
> end)
> ```

### 현재 UIGroup 상태
| .ui | GroupType | DefaultShow | 용도 |
|---|---|---|---|
| DefaultGroup | DefaultType(1) | true | (현재 비어 있음) |
| PopupGroup | DefaultType(1) | true | 상시 HUD(`UIMyInfo`) + 공용 팝업 |
| StatWindow | UIType(2) | false | 스탯창 (S) |
| SkillWindow | UIType(2) | false | 스킬창 (K) |
| **Inventory** | UIType(2) | **true** | 인벤토리 (**I**) — 컨트롤러가 그룹 내부 `@Component`라 true 필수 |
| **EquipWindow** | UIType(2) | true | 장비창 (**E**) — 컨트롤러가 `@Logic`이라 `UIManager.Register`가 즉시 내림 |
| **WorldMap** | UIType(2) | true | 월드맵 (M) — 컨트롤러가 `@Logic`이라 `UIManager.Register`가 즉시 내림 |
| **OfflineReward** | UIType | true | 오프라인 보상 수령 — **단축키 없음**, 로그인 시 자동 팝업 |

> 모든 창이 **정적 `.ui` + UIManager 등록** 방식으로 통일됨 (런타임 스폰 방식은 폐기). 창 하나 = 독립 root UIGroup 하나 — 다른 창의 그룹 안에 형제로 넣지 말 것.

### 인벤토리(I) ↔ 장비창(E) 분리 (2026-08-02)

예전엔 `ui/Inventory.ui` 한 창 안에 아이템 그리드(좌)와 장비 슬롯+아바타(우)가 붙어 있었고, `InventoryUILogic`이 **I와 E를 같은 `_UIWindowId.Inventory`에 바인딩**해서 두 키가 같은 창을 열었다. 지금은 독립된 창 2개다.

| | 인벤토리 | 장비창 |
|---|---|---|
| 키 / 창 ID | `I` / `_UIWindowId.Inventory` | `E` / `_UIWindowId.Equip` |
| `.ui` | `ui/Inventory.ui` (61 엔티티) | `ui/EquipWindow.ui` (116 엔티티) |
| 컨트롤러 | `UIInventory` (`@Component`, 그룹 내부) | `UIEquipWindow` (`@Logic`) |
| 탭 | 장비/소비/설치/기타/캐시 | 장비/캐시/펫/AD |
| 팝업 | 자체 `EquipPopup` + `UsePopup` | 자체 `EquipPopup` |

- **장비창 슬롯 25개 중 실제 연동은 10개**(`GearCategoryEnum`이 매핑하는 것). 나머지(반지4·훈장·뱃지·엠블렘·벨트·안드로이드·기계심장·이마·눈장식 등)는 회색 라벨, 펜던트확장/포켓은 자물쇠 아이콘. **슬롯을 살릴 때 UI 재배치는 불필요** — `UIEquippedGearPanel.SlotEntityByGearCategory`에 한 줄 추가하고 그 엔티티에 `script.UIEquippedGearGridCell`만 붙이면 된다.
- 캐시/펫/AD 탭도 같은 성격 — 레이아웃만 있고 데이터 모델이 없다.
- **팝업을 두 창이 공유하지 못하는 이유**: `GetChildByName`은 UIGroup 루트를 넘지 못한다. `_EntityService:GetEntityByPath`로는 찾을 수 있지만, 팝업이 닫힌 창의 자식이면 부모 그룹이 `Enable=false`라 띄울 수 없다. 그래서 각 창이 자기 인스턴스를 갖는다. 공유하려면 팝업을 **제3의 상시 root UIGroup**으로 빼야 한다.
- `UIInventory`는 더 이상 `EquippedGearPanel` / `TextName` / `TextLevel`을 갖지 않는다. 장비 관련 표시는 전부 `UIEquipWindow` 소관.
- 인벤 탭 아이콘은 **예전 무기/방어구 아이콘 그대로**다(소비/설치/캐시에 안 맞음). 라벨만 `UIInventoryTabHolder.TabNames`로 교체됐다.

### `.ui` ↔ `.mlua` 바인딩
UUID는 **빌더가 자동 주입**(`b.write(path, { bind: { mlua, props } })`). 수동 드래그 바인딩 금지.
행이 많은 목록은 **행 루트만 바인딩**하고 내부 요소는 `GetChildByName`으로 조회 (스킬창 21개 프로퍼티로 10행 처리).

### 입력 키 매핑

창 토글 키는 전부 `UIManager:BindToggleKey`로 등록된다 — 아래가 **등록 위치**의 전부다.

| 키 | 동작 | 등록 위치 |
|---|---|---|
| `S` | 스탯창 | `StatWindow:OnBeginPlay` (guard: `IsJobReady`) |
| `K` | 스킬창 | `SkillWindow:OnBeginPlay` |
| `I` | 인벤토리 | `InventoryUILogic:OnBeginPlay` (guard: `PlayerInventory.InitSyncEnd`) |
| `E` | 장비창 | `UIEquipWindow:OnBeginPlay` (같은 guard) — **`InventoryUILogic`이 아니다** |
| `M` | 월드맵 | `WorldMap:OnBeginPlay` |
| `ESC` | 최상단 창 닫기 | `UIManager` 내장 |

창이 아닌 키(UIManager 관할 아님):

| 키 | 동작 | 소유 스크립트 |
|---|---|---|
| `Z` | 드랍 획득 | `DropPickupLogic` (클라 → 서버 RPC 1회) |
| `↑` | 포탈 이용 | `PortalUseComponent` |
| `Ctrl` | 공격 | `PlayerAttack` |

---

## 10. 전투 시스템 설계

### 공격 → 피격 파이프라인
```
플레이어 Ctrl → PlayerAttack.NormalAttack (서버)
  → self:Attack(size, offset)                  [기본 HitBox 충돌그룹]
  → PlayerAttack.CalcDamage → _DamageCalcLogic:CalcPlayerDamage
  → 몬스터 HitComponent.OnHit → HitEvent
    → Monster.HandleHitEvent: HP 감소, killer 기억
    → MonsterSfx.HandleHitEvent: 타격음
    → (HP 0) Monster.Dead
        → ChangeState("DEAD") + HitComponent 비활성
        → GrantRewards(): _RewardCalcLogic으로 최종 메소(±20%)/경험치/아이템드랍여부 계산
        → MonsterRewardLogic.GrantKillRewardWithItem (경험치 즉시 + 메소/아이템 드랍 스폰)
        → (IsBoss=true) NotifyLinkedPortal → BossPortalComponent.NotifyBossDefeated(killer)
        → 사망음 → CorpseDuration 후 숨김 → RespawnDelay 후 Respawn (ChangeState("IDLE"))

몬스터 접촉 → MonsterContactAttack (타이머, 서버)
  → AttackFast(몸 주변) → CalcDamage → _DamageCalcLogic:CalcMonsterDamage
  → 플레이어 HitComponent → HitEvent
    → (엔진 자동) PlayerComponent.Hp 차감
    → PlayerHitHandler: 피격음 + i-frame(0.5초) + 로그만 (HP는 건드리지 않음)
```

### 데미지 계산 (`DamageCalcLogic`)
```
jobCode  = attacker.PlayerJob:GetActiveJob()      -- 하드코딩 없음
jobData  = JobDataLogic:GetData(jobCode)
유효스탯  = MainStat + SubStat × SubStatWeight(0.2)
공격력    = AttackType이 물리면 GetAtk(), 아니면 GetMatk()
raw      = 공격력 × (100 + 유효스탯) / 100
→ ApplySkillCoefficient(raw)   -- seam (스킬 계수)
→ ApplyCritical(raw)           -- seam (CriticalRate=0이라 현재 pass-through)
→ ApplyDefense(raw)            -- seam (몬스터 방어력)
→ max(1, floor(raw))
```

### 보상 계산 (`RewardCalcLogic`)
```
메소  = base × random(0.8~1.2) → ApplyMesoRateBonus(amount, killer, isOffline=false) → max(1, floor)
경험치 = base → ApplyExpRateBonus(amount, killer, isOffline=false)
아이템 = DropItemId > 0 이고 random(0~100) < ApplyItemRateBonus(DropItemChance, killer, false) 일 때만 드랍

(오프라인 정산은 같은 seam을 isOffline=true로 호출 → 영구 버프만 합산)
```

### 충돌 그룹
커스텀 Player/Monster 충돌그룹 없음. 전부 기본 `HitBox` + `IsAttackTarget`으로 대상 필터.

### 보상 밸런스 (현재, 2026-08-12 갱신)
- 달팽이: 경험치 5, **메소 30(±20% 랜덤)**, 접촉 데미지 5, HP 500, 순찰 ±3, **리스폰 7.5초**.
  - map01~04에 **각 30마리** 배치(`Snail_01`~`Snail_30`). 전부 모델 기준값으로 통일돼 있다.
  - 📌 예전 `map01/Snail01` 하나는 맵 인스턴스에서 `MesoReward`가 **1000**으로 덮여 있어 혼자 값이 달랐다. 30개 균일 배치로 교체하면서 제거됨. **실제 수치는 T4에서 재산출 예정.**
- 더미: 접촉 데미지 0, `IsPracticeTarget`(안 죽음), HP 1000. **방치 보상 집계에서 제외됨.**
- 거대버섯(테스트 보스): 경험치 50, **메소 150(±20% 랜덤)**, HP 100, `Behavior=Static`, `IsBoss=true`. **방치 보상 집계에서 제외됨.**

---

## 11. 스킬 시스템 현황

### 데이터 (`SkillDataSet.csv` — 더미 50개)
| 컬럼 | 설명 |
|---|---|
| `Id` | `1000 + 차수×100 + 번호` (1001~1410) |
| `JobCode` | 10 (Adele) |
| `Tier` / `Slot` | 0~4차 / 0~9 (스킬창 탭·행에 직결) |
| `Name` / `Description` | `0차 1번스킬` / `0차 1번스킬의 더미 설명입니다.` |
| `MaxLevel` | 차수별 10 / 15 / 20 / 25 / 30 |
| `Damage`, `Cooldown`, `MpCost` | 더미 수치 (**아직 미사용**) |
| `IconRUID` | 실제 MSW 스킬 아이콘 스프라이트 (32×32, 50개 전부 상이) |

### 진행 흐름
```
레벨업 → JobLevelChangedEvent
  → PlayerStat:  AbilityPoints += 5   (스탯 포인트)
  → PlayerSkill: SkillPoints   += 5   (스킬 포인트)

스킬창 K → 차수 탭 → 행 "+" 클릭
  → SkillWindow:LearnSlot → PlayerSkill:RequestLearnSkill(id)  [클라]
  → PlayerSkill:LearnSkill(id)                                  [서버 검증 후 커밋]
  → SyncSkillLevel(RPC) + SkillPoints(@Sync)
  → PlayerSkillChangedEvent → SkillWindow:Refresh
```

### 미구현 (다음 단계)
스킬을 **배우기만** 할 뿐 시전·쿨다운·데미지 적용이 없음. 붙일 자리:
- 단축키 → `PlayerSkill:GetSkillLevel(id)` 확인 → `PlayerAttack` 계열에 스킬 공격 추가
- `DamageCalcLogic:ApplySkillCoefficient`에 `SkillData.Damage` 반영
- `MpCost` 소모 → **MP 시스템 선행 필요**

---

## 12. 남아 있는 작업의 기술 메모

> 🔴 **우선순위·순서는 여기가 아니라 [`Docs/MapleStageRPG-M1-GDD.md`](Docs/MapleStageRPG-M1-GDD.md) §6이 소유한다.**
> 이 절은 각 항목의 **"어디가 막혀 있고 어떤 패턴을 재사용하면 되는가"** 라는 기술 메모만 남긴다.
> 2026-08-12 기준 C(맵 이동 배선)는 완료됐고, B(밸런스)는 T4로 이관됐다.

### 🔴 A. 오프라인 보상에 드롭 아이템/장비 추가 — 사용자가 다음에 원하는 기능

**결론: 지급 계층은 이미 준비됐고, 저장·데이터·UI 3곳만 막힌다. 아키텍처를 뜯을 부분은 없다.**

**이미 되는 것**
| 항목 | 근거 |
|---|---|
| 번들 지급에 아이템 슬롯 | `PlayerRewardLogic:GrantBundle`이 처음부터 `Items = {{ItemId, Count}, ...}`를 받는다. 실측 통과(`[PlayerReward] item id=60001 x1`) |
| 인벤 만실 대비 | `GrantItemsAtomic` = `TryAddMultipleItems`(시뮬 선행 → 전부 아니면 전무) |
| 아이템 드롭률 버프 | `RewardCalcLogic:ApplyItemRateBonus(chance, player, isOffline)` 배선 완료 → 오프라인 아이템 드롭을 구현할 때 `isOffline=true`로 부르면 **영구 버프가 자동 적용**. 단 현재 `SetSource` 생산자가 0개라 실효 0% (§4) |

→ `OfflineRewardLogic:ClaimFor`가 만드는 번들에 `Items` 키 하나 추가하면 **지급은 끝**.

**막히는 것 3가지**

1. 🔴 **`PlayerOfflineReward`가 스칼라만 저장한다** (최대 걸림돌)
   현재 `PendingExp`/`PendingMeso`/`PendingSeconds`/`PendingStageId`/`PendingSubscribed` 전부 `@TargetUserSync` 원시값.
   아이템은 **가변 길이 목록**이라 못 담고, `@TargetUserSync`는 table을 못 싣는다.
   → **이미 만든 패턴을 그대로 쓸 것**: 장비 잠재/추가옵션의 `GearOptionLinesStruct` 문자열 직렬화(`"타입,값,타입,값"`)가 정확히 같은 문제를 푼 것이다.
   `PendingItems` 문자열 필드 1개 + DB 키 `"PI"` 추가. DB 키 추가는 2026-08-02에 `"PB"`로 한 번 해봤으니 그 diff를 그대로 따라가면 된다(§7).
   ⚠️ **`AddPending`이 누적 방식이므로 아이템도 누적 병합해야 한다** — 같은 ItemId는 Count를 합치고 다른 ItemId는 append. 덮어쓰면 §7-1 결함을 아이템에서 재현하게 된다.

2. 🟡 **스테이지에 드롭 테이블이 없다**
   기존 드롭은 **몬스터별**(`Monster.model`의 `DropItemId`/`DropItemChance`)이라 "이 스테이지에서 뭐가 떨어지는가"라는 공유 데이터가 아예 없다.
   → `StageDropDataSet.csv` 신설. **여기서 몬스터 드롭까지 같이 흡수하면 드롭 테이블이 한 곳으로 통합된다 — 지금이 가장 싼 시점.**
   📌 **아이템 기대 개수는 이미 절반 준비돼 있다** — `StageFarmRateLogic`이 집계할 때 `rate.Items[itemId] = 분당 기대 개수`를 이미 채운다(`분당 처치 수 × DropItemChance/100 × DropItemCount`). 수령 시 소수부는 **버림 금지**: 기대 2.4개 → 2개 확정 + 40% 확률 1개.

3. 🟡 **수령 UI가 2줄 고정**
   경험치/메소 행이 하드코딩. 아이템은 개수가 가변이라 `gridView` 또는 슬롯 풀 필요.
   → 스킬창이 쓴 **"고정 슬롯 풀 재사용"** 패턴을 그대로 적용 가능.

**✅ 드롭 모델 결정됨 (2026-08-12)** — 사용자 확정: **추정 킬 수 × 드롭률**.
`StageFarmRateLogic`이 이미 `분당 처치 수`를 실제 젠 위치에서 산출하므로, "스테이지별 킬속도 데이터가 필요하다"는 예전 단점은 해소됐다. 온라인 사냥과 **같은 드롭률·같은 킬 수**를 쓰므로 두 경로가 어긋날 수 없다.

---

### ✅ B. 밸런스 — T4로 이관
자동 집계 전환으로 수치가 바뀌었다(1-1~1-4 = 시간당 메소 432,000 / 경험치 72,000). 진행 역전(1-4 > 2-1)도 함께 발생.
**100 스테이지 곡선과 실제 수치는 `Docs/MapleStageRPG-M1-Phase0.md` T4에서 일괄 재설계한다.** §7 참고.

### ✅ C. 맵 이동 ↔ 스테이지 연동 배선 — 완료 (2026-08-12)
`PlayerStageProgress.OnMapEnter(Entity)`(ServerOnly)가 모든 맵 전환을 받는다. 포탈이 아니라 플레이어 훅에 단 이유와 실측 결과는 §4 "스테이지" 참고.

### 🟡 D. 강화 / 잠재 UI
로직은 완성됐고 창이 없다. `_GearEnhanceLogic:RequestEnhanceGear(guid)` / `_GearOptionRollLogic:RequestRerollPotential(guid)` 호출로만 동작.
`GearEnhanceLogic:GetNextEnhanceCost(player, guid)`가 UI용 가격 조회를 이미 제공.

### 🟡 E. 월정액 결제 연동
`PlayerSubscription:Activate(기간)`을 **서버에서 구매 검증 후 호출**하는 곳만 만들면 됨. `IsActive()`를 읽는 쪽은 무수정.

### ⬜ F. 기존 대기 항목 (이전 세션에서 이월)
1. ~~**map04 지형 제작**~~ → ✅ **불필요**. 발판 42개가 이미 있었다(§7 정정). 진행 차단 요소 아님.
2. **실제 보스 라운드 구성** — BossMap01/거대버섯은 테스트용. §4 "보스 포탈 게이트" 패턴 재사용.
3. **플레이어 사망/부활** — HP 0에서 멈추기만 함. **스테이지 난이도 게이팅의 전제**라 GDD에서 우선순위가 올라갔다(Phase 1).
4. **스킬 실제 효과** → **MP 시스템** → **크리티컬** → **세트효과** → **퀘스트/상점 UI**.

### ⬜ G. 미검증으로 남은 것 (정직하게)
- **강화 파괴/하락 미발생** — 테스트에서 6성까지만 갔고 그 구간은 페널티 0. **12성 이상 확인 필요.**
- **저장 실패 경로** — `ReportSaveResult`/`OnSavedToDB` 재시도 분기는 실제 `PartialFailure`/`ResourceExhausted`가 나야 찍힌다. 코드 경로만 확인됨.
- **`AdminLogic` 거부 경로** — Maker 플레이 중엔 `AllowInMakerPlay=true`로 통과. **published 환경에서 확인 필요.**
- **오프라인 수령 창의 실제 렌더링** — 열렸다는 로그 + `textRate.Text` 값까지는 확인(`월정액 적용  70%`). **레이아웃 육안 확인은 여전히 안 함.**
- **`ClaimFor`의 지급 실패 분기** — 성공 경로(`granted == true`, 경고 없음)만 실측. `false` 분기는 만렙 EXP나 재화 지급 실패를 인위적으로 만들어야 찍히므로 **코드 경로만 확인**됨 (§7-4).
- **인벤토리/장비창의 실제 렌더링** — 상태값은 전수 실측했다(창 독립 개폐, 탭 라벨 5종, 그리드 4열, 용량 `10 / 100`, 장비 슬롯 아이콘 10/10, 팝업 텍스트 참조 3종, ESC가 최상단만 닫음). **육안 레이아웃 확인은 안 함** — 슬롯 간격·겹침·잘림은 사용자 실측 필요. `ui_lint` 경고 20건(L007 터치 88px, L015/L016 비대칭 슬롯 간격)은 의도된 것으로 판단했으나 화면에서 재확인 권장.

### 작업 전 체크
- `refresh` → `logs(kind=build)` **에러 0** 확인 후 진행.
- `.ui`/`.model`/`.map`은 반드시 빌더 경유.
- 새 몬스터·새 창은 §4 / §9의 공용 경로 사용 (스크립트 새로 만들지 말 것).
- 직업 조회는 `_PlayerLookupLogic:GetActiveJob(player)` — `player.PlayerJob:GetActiveJob()` 직접 호출 금지.
- 창 단축키는 `_UIManager:BindToggleKey` — 창 스크립트에서 `KeyDownEvent`를 직접 구독하지 말 것.
- 매 프레임 도는 코드에는 더티 체크를 넣을 것 (§8).
- 새 보스 라운드는 §4 "보스 포탈 게이트" 패턴 그대로 재사용 (게이트 포탈에 `BossPortalComponent`+`BossKey`, 보스 몬스터에 `IsBoss=true`+`LinkedPortal`).
- **지급은 `_PlayerRewardLogic` 경유** — `AddResource`/`AddExp`/`TryAddItem`을 직접 호출하지 말 것.
- **획득량 seam을 새로 호출할 땐 `isOffline` 인자를 의식할 것** — 사냥/즉시 지급은 `false`, 오프라인·우편처럼 "지나간 시간을 정산"하는 경로는 `true`(영구 버프만). 빠뜨리면 LSP가 에러로 잡아준다.
- **새 영속 컴포넌트는 `PlayerDBManager`의 레지스트리 목록에 이름 1줄** (`GetRequiredComponentNames` / `GetOptionalComponentNames`). 4개 블록을 따로 고치던 방식은 폐기됨 (§4).
- **스테이지는 `_StageLogic:Pack/Format`** — `Chapter*1000+Sub` 계산을 직접 쓰지 말 것.
- **스테이지 수급은 `_StageFarmRateLogic:GetEffectivePerMinute`** — `StageData.ExpPerHour`/`MesoPerHour`를 직접 읽지 말 것 (그건 오버라이드 필드다, §4).
- **몬스터 수치를 바꿀 땐 `.model` + 배치된 맵 인스턴스 양쪽** — 인스턴스가 미러 사본을 들고 있고 런타임은 그쪽을 쓴다 (§4).
- **UI 좌표는 `middle-center` + 부모 중심 오프셋** 권장 (§8의 +Y 방향 함정).
- **기존 `.ui` 수정은 `UIBuilder.load()` + patch** — 재생성하면 `TextComponent`/컨트롤러/탭 자식 구조가 날아간다 (§8).
- **장비 슬롯을 새로 살릴 땐** `UIEquippedGearPanel.SlotEntityByGearCategory` 한 줄 + 해당 엔티티에 `script.UIEquippedGearGridCell` 부착. 레이아웃은 이미 있다 (§9).

---

## 부록: 참고 사항

- **테스트 방식**: 사용자가 직접 인게임 테스트. AI는 코드 작성 + 빌드 로그/런타임 로그/스크립트 검증 담당. **단, 로그 텍스트만으로 "몇 번 실행됐는지" 단정하지 말 것** — 화면 실측/스크린샷과 교차검증 (§8 "검증 한계" 참고, 2026-07-27 피격 데미지 2배 버그 조사에서 로그 콘솔 collapse로 추정되는 현상 실제로 겪음).
- **MCP 재연결**: Maker MCP가 간헐적으로 끊김 → ToolSearch로 `select:mcp__msw-maker-mcp__maker_*` 재로드.
- **빌드 검증 루프**: 파일 수정 → `refresh` → `logs(kind=build)` 에러 0 → (필요시) `play` → `logs(kind=normal)` → `stop`.
- **UI 버튼 자동 클릭 불가**: `maker_mouse_input`은 엔진 관리 버튼을 못 누름. 대신 `maker_execute_script`로 핸들러(`_SkillWindow:SelectTab(3)`, `ps:RequestLearnSkill(id)` 등)를 직접 호출해 검증.
- **런타임 로그가 클 때**: `maker_logs`가 토큰 한도를 넘으면 파일로 저장됨 → `node -e`로 JSON 파싱해 원하는 태그만 추출.
