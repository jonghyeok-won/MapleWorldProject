# PROJECT_STATUS.md

> MapleStory Worlds (MSW) 프로젝트 인수인계 문서
> 최종 업데이트: 2026-07-27 (재사용·최적화 리팩터링 반영)

> ⚠️ **리팩터링 직후 상태 — Maker `refresh` 미실행.**
> `RootDesk/MyDesk/Player/PlayerLookupLogic.mlua`가 신규 파일이라 `.codeblock`이 아직 없습니다.
> refresh 전에는 `_PlayerLookupLogic`이 nil이라 **데미지 계산 · 스탯창 · 스킬창 · 경험치 보상이 전부 실패**합니다.
> 다음 세션 첫 작업: `refresh` → `logs(kind=build)` 에러 0 확인 → `play`로 §12 체크리스트 실측.

---

## 1. 프로젝트 개요

- **플랫폼**: MapleStory Worlds (MSW), mLua 스크립트 기반
- **맵 타입**: MapleTile (`TileMapMode = 0`, 사이드뷰 플랫포머 · 발판 + 중력) — map01~04, BossMap01 전부
- **장르**: 메이플스토리풍 사이드스크롤 액션 RPG (전투 · 스탯 성장 · 장비 · 스킬 · 다중 맵 이동 · 보스 게이트)
- **직업**: 현재 Adele 1종 (`JobDataSet` 1행). **코드는 다직업 대응 완료** — §4 "활성 직업" 참고
- **CoreVersion**: `26.5.0.0`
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
| 포탈 4맵 이동 (↑키) | ⚠️ | map01→02 페어링 완료, **map04 지형 없음** |
| **보스 포탈 게이트 (1회성 보스 라운드)** | ✅ | 보스 처치 전까지 다음맵 포탈 잠금, 처치 시 해제 + 보스룸 입구 영구 잠금, **DB 영구 저장** |
| **플레이어 조회 단일 소유자** | ✅ | `PlayerLookupLogic` — `GetActiveJob`/`IsJobReady` (기존 7곳 중복 제거) |
| **MP 파생값 단일 소유자** | ✅ | `PlayerStat:GetMaxMp()/GetMp()` — HUD·스탯창이 같은 메서드를 읽음 |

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
│   └── PlayerLookupLogic.mlua      # ★ 플레이어 조회 단일 소유자 (@Logic) — GetActiveJob/IsJobReady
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
│   ├── InventoryUILogic.mlua       # I/E키 → 인벤 토글 (스폰 안 함)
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
│   └── UI/UIInventory.mlua         # 인벤 UI 컴포넌트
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

map/  map01~04.map (전부 MapleTile), BossMap01.map(테스트 보스룸)
ui/   DefaultGroup.ui, PopupGroup.ui, StatWindow.ui, SkillWindow.ui, Inventory.ui, WorldMap.ui
Global/ DefaultPlayer.model (커스텀 컴포넌트 부착)
```

### DefaultPlayer.model 부착 커스텀 컴포넌트
`script.PlayerAttack`, `script.PlayerHitHandler`, `script.PortalUseComponent`,
`script.PlayerStat`, `script.PlayerSkill`, **`script.PlayerBossProgress`**
(+ 기존 PlayerDBManager, PlayerJob, PlayerInventory, PlayerInputConfig, PlayerResource)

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
  - **향후 "메소/경험치/아이템 획득량 옵션"은 이 3개 `ApplyXRateBonus` seam에 배율만 추가하면 됨** (현재는 pass-through, `DamageCalcLogic`과 동일 패턴)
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

### 아이템
- **ItemUseLogic** (`@Logic`): 소비아이템 효과. 핸들러 시그니처 `fn(playerEntity, params) -> boolean`.
  - 기본 제공: `Heal` / `HealPercent` / `GainResource` / `GainExp`
  - `PlayerInventory:UseItem`이 **소비 전에** `HasHandler`로 검사 → 미구현 효과가 아이템을 먹지 않음
  - 추가 = `Init()`에 항목 1줄 + `ItemDataSet` 행 1개
- **PlayerInventory**: 장착/해제 뮤테이션을 `ApplyAttachLocal(job, guid, force)` / `ApplyDetachLocal(job, cat)` **공용 1벌**로 통합.
  - `force=false`(서버, 슬롯 점유 시 에러코드) / `force=true`(클라, 서버 결과 미러링)
  - 단일·대량(GM) 경로 모두 이 함수 경유 → 새 장착 규칙을 한 곳에만 작성

### 드랍/포탈
- **DropItem**: `MesoAmount` + `ItemId`/`ItemCount`. `HasMeso()`/`HasItem()`.
- **DropPickupLogic** (`@Logic`): Z키 → 반경 2 획득. 아이템은 `ItemFactoryLogic:TryAddItem` 경유(용량/스택/만료 규칙 적용). **인벤 만실이면 드랍을 파괴하지 않고 땅에 남김.**
- **PortalGate / PortalUseComponent**: 이전과 동일 + `BossPortalComponent` 잠금 체크 (위 "보스 포탈 게이트" 참고).

---

## 5. 아직 구현하지 않은 기능

- **스킬의 실제 효과**: 배우고 레벨은 오르지만 **시전·쿨다운·데미지 적용이 없음**. `SkillData`에 `Damage`/`Cooldown`/`MpCost` 컬럼과 `DamageCalcLogic:ApplySkillCoefficient` seam은 준비됨.
- **플레이어 사망/부활**: HP 0에서 멈추기만 함.
- **map04 지형**: 발판 0개 → 낙하.
- **크리티컬 / 보스 추가 데미지**: `DamageCalcLogic`에 seam만 존재.
- **장비 강화/잠재/세트**: `GearStatCalcLogic`에 seam만 존재.
- **MP 시스템**: 실제 MP 없음. `50 + 레벨×10` 파생값이지만 **`PlayerStat:GetMaxMp()/GetMp()` 단일 소유자**를 거치므로
  실제 MP를 넣을 때 **교체 지점은 이 두 메서드 1곳뿐** (예전엔 HUD·스탯창 2곳에 하드코딩돼 있었음).
- **다이아(Type 2) 획득처**: 표시만 됨.
- **퀘스트/상점 UI**: UIManager로 추가 가능하도록 설계만.
- **스킬 아이콘 외 실제 직업 2종**: `JobDataSet` 1행뿐 (코드는 대응 완료).
- **실제 스테이지별 보스 라운드**: 현재 BossMap01 + 거대버섯 1개는 **테스트용**. 5~10스테이지마다의 실제 보스맵/보스 몬스터/`BossKey` 배치는 아직 안 만듦 — §4 "보스 포탈 게이트" 패턴 그대로 재사용하면 됨.
- **획득량 옵션 (메소/경험치/아이템)**: `RewardCalcLogic`의 `ApplyMesoRateBonus`/`ApplyExpRateBonus`/`ApplyItemRateBonus` seam만 준비됨, 실제 스탯/버프/아이템 연동은 없음.

---

## 6. 앞으로 구현 순서 (권장)

1. **map04 지형 제작** (Maker 타일 툴) + 포탈 좌표 정합 — 유일한 진행 차단 요소.
2. **실제 보스 라운드 구성**: 테스트 배치(BossMap01/거대버섯)를 참고해 5~10스테이지마다 실제 보스맵/몬스터/`BossKey`를 §4 패턴대로 추가.
3. **밸런스 재조정**: 현재 공격력 31, 달팽이 HP 500 → 약 14~18방. 몬스터 HP 하향 검토. 메소 보상은 이번 세션에 축소함(달팽이 30, 랜덤 ±20%) — 전체 밸런스 재점검 필요.
4. **플레이어 사망/부활** (`PlayerComponent:ProcessDead/ProcessRevive`).
5. **스킬 실제 효과**: 단축키 시전 + 쿨다운 + `ApplySkillCoefficient` 연결.
6. **MP 시스템** (스킬 소모 자원으로 필요) — `PlayerStat:GetMaxMp()/GetMp()` 본문만 교체하면 됨(표시 코드 무수정).
7. **장비 강화** → 공격력 성장 곡선.
8. **크리티컬** (`DamageCalcLogic.CriticalRate` 활성 + 장비 옵션 연결).
9. **획득량 옵션** (메소/경험치/아이템) — `RewardCalcLogic`의 3개 seam에 배율 연결.
10. **퀘스트/상점 UI**.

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

---

## 7. 현재 알려진 버그 / 이슈

### 🟡 `[LWA-3048] DuplicateComponent` 경고 (동작 영향 없음)
- **증상**: `"엔티티에 'PlayerStat'이 이미 존재하지만 'PlayerSkill'가 추가됐습니다. 향후 추가되지 않도록 변경될 예정입니다."`
- **확인**: 런타임 조회로 **두 컴포넌트 모두 정상 동작** 확인 (`PlayerStat AP/Str합계`, `PlayerSkill SP/스킬레벨` 전부 정상).
- **리스크**: 메시지대로 MSW가 향후 이 방식을 막으면 스크립트 컴포넌트 부착 방법을 바꿔야 함. 현재는 무해.

### 🟡 map04 낙하
- map04에 발판 없음 → 이동 시 무한 낙탄.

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

- **검증 규칙을 클라·서버가 공유**: 예) `PlayerSkill:CanLearnSkill`을 UI 회색 처리와 서버 거부에 동시 사용 → 규칙 드리프트 방지.
- **매직넘버 금지**: 창 ID → `_UIWindowId`, 재화 타입 → `_ResourceTypeEnum`, 직업 → `_PlayerLookupLogic:GetActiveJob()`, 보스 게이트 → `BossKey` 문자열(레지스트리 조회, UUID 하드코딩 금지).
- **프레임 경로에는 더티 체크를 반드시 둘 것**: 상시 표시 HUD(`UIMyInfo`)가 매 프레임 전체 재계산을 하고 있었음
  (데이터셋 조회 2회 + JobData 조회 + Vector2 3개 + `string.format` 4개 / 프레임).
  **바뀔 때만 그리기** — 값 변화 이벤트가 있으면 그것을 쓰고, 없으면(HP처럼) 폴링하되 직전 값과 비교할 것.
- **조용한 폴백 금지**: 문자열 스위치(`MonsterAI.Behavior` 등)는 인식 못 한 값에 `log_warning`을 남길 것.
  무증상 폴백은 오타와 "의도한 기본값"을 구분할 수 없게 만듦.

### MSW 기술적 교훈 (재발 방지)
- **`PlayerComponent.Hp`는 네이티브라 엔진이 `HitEvent`에 자동으로 차감함** — 커스텀 몬스터 `Hp`(엔진이 모르는 필드)와 달리, 플레이어 HP를 스크립트에서 또 차감하면 2배 데미지가 됨. (2026-07-27 발견, §7 참고)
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
| **Inventory** | UIType(2) | **true** | 인벤토리 (I/E) — 컨트롤러가 그룹 내부 `@Component`라 true 필수 |
| **WorldMap** | UIType(2) | true | 월드맵 (M) — 컨트롤러가 `@Logic`이라 `UIManager.Register`가 즉시 내림 |

> 모든 창이 **정적 `.ui` + UIManager 등록** 방식으로 통일됨 (런타임 스폰 방식은 폐기). 창 하나 = 독립 root UIGroup 하나 — 다른 창의 그룹 안에 형제로 넣지 말 것.

### `.ui` ↔ `.mlua` 바인딩
UUID는 **빌더가 자동 주입**(`b.write(path, { bind: { mlua, props } })`). 수동 드래그 바인딩 금지.
행이 많은 목록은 **행 루트만 바인딩**하고 내부 요소는 `GetChildByName`으로 조회 (스킬창 21개 프로퍼티로 10행 처리).

### 입력 키 매핑

창 토글 키는 전부 `UIManager:BindToggleKey`로 등록된다 — 아래가 **등록 위치**의 전부다.

| 키 | 동작 | 등록 위치 |
|---|---|---|
| `S` | 스탯창 | `StatWindow:OnBeginPlay` (guard: `IsJobReady`) |
| `K` | 스킬창 | `SkillWindow:OnBeginPlay` |
| `I` / `E` | 인벤토리 | `InventoryUILogic:OnBeginPlay` (guard: `PlayerInventory.InitSyncEnd`) |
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
메소  = base × random(0.8~1.2) → ApplyMesoRateBonus(seam) → max(1, floor)
경험치 = base → ApplyExpRateBonus(seam)
아이템 = DropItemId > 0 이고 random(0~100) < ApplyItemRateBonus(DropItemChance)(seam) 일 때만 드랍
```

### 충돌 그룹
커스텀 Player/Monster 충돌그룹 없음. 전부 기본 `HitBox` + `IsAttackTarget`으로 대상 필터.

### 보상 밸런스 (현재, 2026-07-27 축소 반영)
- 달팽이: 경험치 5, **메소 30(±20% 랜덤)**, 접촉 데미지 5, HP 500, 순찰 ±3, 리스폰 5초.
- 더미: 접촉 데미지 0, `IsPracticeTarget`(안 죽음), HP 1000.
- 거대버섯(테스트 보스): 경험치 50, **메소 150(±20% 랜덤)**, HP 100, `Behavior=Static`, `IsBoss=true`.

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

## 12. 다음 세션에서 가장 먼저 해야 할 작업

### 0. ⚠️ 리팩터링 검증 (다른 무엇보다 먼저)

재사용·최적화 리팩터링이 **런타임 미검증 상태**로 남아 있다. LSP `diagnose`는 전 파일 errors=0이지만,
Maker MCP가 연결되지 않아 `refresh` / `play` / `logs`를 **한 번도 돌리지 못했다**.

1. **`refresh`** — `Player/PlayerLookupLogic.mlua`가 신규라 `.codeblock`이 없다.
   **이걸 안 하면 `_PlayerLookupLogic`이 nil이라 데미지·스탯창·스킬창·경험치 보상이 전부 죽는다.**
2. `logs(kind=build)` **에러 0** 확인.
3. `play` 후 아래 로그가 전부 뜨는지 확인 (전부 이번에 심어둔 positive evidence):
   ```
   [UIMyInfo] bound to LocalPlayer, job events connected
   [StatWindow] registered, S bound
   [SkillWindow] registered, K bound
   [WorldMap] registered, M bound
   [InventoryUILogic] I/E bound to inventory toggle
   ```
4. 실측 항목:
   - **S / K / I / E / M / ESC 전부 동작** (키 구독이 UIManager 1곳으로 옮겨졌으므로 전수 확인 필요)
   - **레벨업 시 HUD 갱신** → `[UIMyInfo] job info repainted` (HUD가 폴링 → 이벤트 구동으로 바뀜.
     저 두 이벤트를 거치지 않고 레벨/경험치를 바꾸는 경로가 있으면 HUD가 안 따라온다)
   - **Z 획득** → `Pickup: N drop(s) collected` (드랍 여러 개를 한 번에 먹는지, 사운드가 1번만 나는지)
   - **몬스터 순찰/추적** → `[MonsterAI] ... mode=0/1/2`, `unknown Behavior` 경고가 없는지

### 1. 이후 기능 작업

1. **보스 게이트 실제 동작 재확인** — `PlayerHitHandler` HP 중복차감 버그를 고쳤으니, 보스전 포함 전투 전반이 여전히 정상인지 한 번 더 실측 권장.
2. **map04 지형 제작** — Maker 타일 툴로 발판 배치 후 포탈 좌표 정합.
3. **실제 보스 라운드 구성** — 테스트 배치(BossMap01/거대버섯)를 지우거나 실제 콘텐츠로 교체하고, 5~10스테이지 간격의 진짜 보스맵들을 §4 패턴대로 추가.
4. **밸런스 재조정** — 공격력 31 vs 달팽이 HP 500, 메소 보상 축소분 포함 전체 재점검.
5. **플레이어 사망/부활** — 현재 HP 0에서 멈추기만 함.
6. 이후 §6 순서대로 (스킬 실효과 → MP → 강화 → 크리티컬 → 획득량 옵션 → 퀘스트/상점).

### 작업 전 체크
- `refresh` → `logs(kind=build)` **에러 0** 확인 후 진행.
- `.ui`/`.model`/`.map`은 반드시 빌더 경유.
- 새 몬스터·새 창은 §4 / §9의 공용 경로 사용 (스크립트 새로 만들지 말 것).
- 직업 조회는 `_PlayerLookupLogic:GetActiveJob(player)` — `player.PlayerJob:GetActiveJob()` 직접 호출 금지.
- 창 단축키는 `_UIManager:BindToggleKey` — 창 스크립트에서 `KeyDownEvent`를 직접 구독하지 말 것.
- 매 프레임 도는 코드에는 더티 체크를 넣을 것 (§8).
- 새 보스 라운드는 §4 "보스 포탈 게이트" 패턴 그대로 재사용 (게이트 포탈에 `BossPortalComponent`+`BossKey`, 보스 몬스터에 `IsBoss=true`+`LinkedPortal`).

---

## 부록: 참고 사항

- **테스트 방식**: 사용자가 직접 인게임 테스트. AI는 코드 작성 + 빌드 로그/런타임 로그/스크립트 검증 담당. **단, 로그 텍스트만으로 "몇 번 실행됐는지" 단정하지 말 것** — 화면 실측/스크린샷과 교차검증 (§8 "검증 한계" 참고, 2026-07-27 피격 데미지 2배 버그 조사에서 로그 콘솔 collapse로 추정되는 현상 실제로 겪음).
- **MCP 재연결**: Maker MCP가 간헐적으로 끊김 → ToolSearch로 `select:mcp__msw-maker-mcp__maker_*` 재로드.
- **빌드 검증 루프**: 파일 수정 → `refresh` → `logs(kind=build)` 에러 0 → (필요시) `play` → `logs(kind=normal)` → `stop`.
- **UI 버튼 자동 클릭 불가**: `maker_mouse_input`은 엔진 관리 버튼을 못 누름. 대신 `maker_execute_script`로 핸들러(`_SkillWindow:SelectTab(3)`, `ps:RequestLearnSkill(id)` 등)를 직접 호출해 검증.
- **런타임 로그가 클 때**: `maker_logs`가 토큰 한도를 넘으면 파일로 저장됨 → `node -e`로 JSON 파싱해 원하는 태그만 추출.
