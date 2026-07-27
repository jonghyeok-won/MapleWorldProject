# 장비 시스템 데이터 구조 설계

> 대상: 강화(Enhance) · 잠재옵션(Potential) · 세트효과(SetEffect) · 업그레이드(Upgrade) 확장을 전제한 장비 데이터 구조
> 작성: 2026-07-25 / 상태: **1~2단계 구현·검증 완료** (§9 참고), 3단계부터 미착수
> 기준 코드: `RootDesk/MyDesk/Inventory/Core/**`

---

## 0. 요약 (한 장으로 보는 설계)

```
[정적 마스터 데이터]  CSV → @Struct  (불변 · 전 플레이어 공유 · 메모리 1벌)
  ItemData ──── ItemGearData        장비 기본 스펙 + SetId + 강화/업그레이드 한도
  GearSetData                       세트ID → 착용 개수별 옵션
  GearEnhanceData                   (티어, 강화단계) → 증가 옵션 · 비용 · 성공률
  GearPotentialOptionData           잠재 옵션 풀 (등급별 가중치)

[인스턴스 데이터]  DB 직렬화  (플레이어별 · 아이템 1개당 1벌)
  ItemStruct ── ItemGearStruct ─┬─ Grade              (기존)
                                ├─ EnhanceLevel       (신규: 강화)
                                ├─ UpgradeApplied/Remain (신규: 업그레이드)
                                └─ GearPotentialStruct   (신규: 잠재 N줄)

[계산 계층]  런타임 파생값  (저장 안 함 · 캐싱)
  GearStatStruct        옵션 번들 (flat / pct)
  GearStatCalcLogic     최종 스탯 단일 진입점
  PlayerStat            소비자 (데미지 공식)
```

**설계의 핵심 한 문장**: 기본 스탯 · 업그레이드 · 강화 · 잠재 · 세트효과를 전부 **`(OptionType, Value)` 한 쌍**으로 통일한다. 그러면 새 시스템 추가가 *스키마 변경*이 아니라 *enum 항목 1개 + 계산식 1줄*이 된다.

---

## 1. 현재 구조와 문제점

### 1.1 현재 구조

| 계층 | 파일 | 역할 |
|---|---|---|
| 정적 | `Data/ItemData/ItemData.mlua` | 아이템 공통 마스터 (Name, RUID, Category…) |
| 정적 | `Data/ItemData/ItemGearData.mlua` | 장비 마스터 (GearCategory, ReqLevel, Str~Matk) |
| 인스턴스 | `Data/ItemStruct/ItemStruct.mlua` | GUID, ItemId, Count, Lock, EndDate |
| 인스턴스 | `Data/ItemStruct/ItemGearStruct.mlua` | IsAttached, Grade |
| 소비 | `Core/PlayerStat.mlua` | 착용 장비 스탯 합산 → 데미지 공식 |

### 1.2 확장을 막는 문제점 3가지

| # | 문제 | 영향 |
|---|---|---|
| **P1** | `PlayerStat:GetEquippedGearDataList()`가 **정적 `ItemGearData`만** 반환하고 인스턴스 `ItemGearStruct`를 버림 | 강화/잠재는 아이템 인스턴스마다 다른 값 → 현재 구조로는 **반영 자체가 불가능**. 최우선 수정 대상 |
| **P2** | 스탯이 `Str/Dex/Int/Luk/Atk/Matk` **고정 6필드**로 하드코딩 | %증가·크리티컬·보스데미지 등 신규 옵션마다 모든 계층에 필드 추가 필요 |
| **P3** | `CalcDamage()`가 매 공격마다 착용 장비 전체를 순회 | 4개 시스템이 붙으면 공격 1회당 순회 비용이 수 배로 증가 |

→ 각각 **§3(계산 계층 신설)**, **§2(OptionType 통일)**, **§6(캐싱)** 으로 해결한다.

---

## 2. 통일 원리 — `GearOptionType`

모든 옵션 공급원(기본 스탯 / 업그레이드 / 강화 / 잠재 1줄 / 세트 1단계)을 **`(OptionType, Value)`** 로 표현한다.

### 2.1 `GearOptionTypeEnum` (신규 `@Logic`)

```
None        = 0

-- flat (절대값 가산)
Str         = 1     Dex   = 2     Int   = 3     Luk  = 4
Atk         = 5     Matk  = 6
MaxHp       = 7     MaxMp = 8     Def   = 9
AllStat     = 10    -- Add 시점에 Str/Dex/Int/Luk 4개로 전개

-- percent (값 10 = +10%)
StrPct      = 21    DexPct = 22   IntPct = 23   LukPct = 24
AtkPct      = 25    MatkPct = 26  MaxHpPct = 27
AllStatPct  = 30    -- Add 시점에 4개 Pct로 전개

-- 특수 (후속 확장 예약)
CritRate    = 41    CritDamage = 42
BossDamage  = 43    IgnoreDef  = 44
```

> ⚠️ **enum 값은 영구 불변 계약이다.** 잠재옵션은 DB에 `OptionType`을 **숫자 ID로 직렬화**하므로, 한 번 배포된 번호를 바꾸면 기존 플레이어의 잠재옵션이 전부 다른 옵션으로 뒤바뀐다. 카테고리별로 번호 구간을 띄워둔 이유가 이것 — 신규 항목은 **빈 번호에 추가만** 하고, 기존 번호는 재사용·재배치 금지.

### 2.2 왜 이게 확장성의 핵심인가

| 요구 | OptionType 통일 전 | 통일 후 |
|---|---|---|
| "잠재에 크리티컬 확률 추가" | ItemGearData·ItemGearStruct·PlayerStat·UI 전부에 필드 추가 | enum에 `CritRate=41` 추가 + CSV 한 줄 |
| "세트효과 5셋에 공격력 %" | 세트 전용 스탯 구조체 별도 설계 | 기존 `GearStatStruct` 그대로 재사용 |
| "강화 단계마다 다른 옵션" | 단계별 필드 하드코딩 | CSV 행마다 `(OptionType, Value)` 지정 |

---

## 3. 계산 계층 (신규)

### 3.1 `GearStatStruct` (신규 `@Struct` · **DB 저장 안 함**)

옵션 번들. 모든 공급원이 이 타입 하나를 만들어 반환하고, 서로 더할 수 있다.

```
property table Flat = {}     -- [optionType] = number
property table Pct  = {}     -- [optionType] = number

method void AddOption(integer optionType, number value)
    -- AllStat / AllStatPct 는 여기서 4개 스탯으로 전개
method void AddStruct(GearStatStruct other)
method number GetFlat(integer optionType)
method number GetPct(integer optionType)
method number Resolve(integer flatType, number baseValue)
    -- 최종값 = (baseValue + Flat[flatType]) * (1 + Pct[대응 Pct 타입] / 100)
```

`Flat`/`Pct`를 분리 보관하는 이유: 합산 순서를 강제하기 위함. `(합연산 전부) → (곱연산 전부)` 순서가 지켜지지 않으면 장비 착용 순서에 따라 스탯이 달라진다.

### 3.2 `GearStatCalcLogic` (신규 `@Logic` · **단일 진입점**)

```
method GearStatStruct GetItemOptions(ItemStruct itemStruct)
    -- 아이템 1개의 최종 옵션 = 기본(ItemGearData) + 업그레이드 + 강화 + 잠재

method GearStatStruct GetSetOptions(table equippedItemStructs)
    -- SetId별 착용 개수 집계 → 충족된 RequireCount 단계들의 옵션 합

method GearStatStruct GetTotalEquipOptions(table equippedItemStructs)
    -- Σ GetItemOptions(각 장비) + GetSetOptions(전체)
```

> **모든 신규 장비 시스템은 `GetItemOptions` 안에 한 줄로 합류한다.** `PlayerStat`·UI·툴팁은 이 Logic만 호출하므로, 시스템이 늘어도 소비자 코드는 그대로다.

### 3.3 최종 스탯 산출 순서

```
주스탯(STR 예시)
  1. 기본      : PlayerStat.Str                       (AP 분배분)
  2. flat 합   : Σ장비{ 기본 + 업그레이드 + 강화 + 잠재 } + 세트
  3. pct 합    : Σ장비{ 잠재 } + 세트
  4. 최종      : floor( (1 + 2) × (1 + 3/100) )

공격력
  1. 기본      : PlayerStat.BaseAtk (5)
  2. flat 합   : Σ장비{ 기본Atk + 업그레이드 + 강화 + 잠재 } + 세트
  3. pct 합    : Σ장비{ 잠재 AtkPct } + 세트 AtkPct
  4. 최종      : floor( (1 + 2) × (1 + 3/100) )

데미지 (기존 공식 유지)
  유효스탯 = 최종주스탯 + 최종부스탯 × 0.2
  데미지   = floor( 최종공격력 × (100 + 유효스탯) / 100 )
           ← 크리티컬 / 보스데미지는 여기에 곱셈 항으로 추가 (확장 지점)
```

---

## 4. 정적 마스터 데이터 (CSV)

### 4.1 `ItemGearDataSet.csv` — 컬럼 추가

기존: `Id,Name,AvatarRUID,GearCategory,ReqLevel,ReqJob,DefaultGrade,Str,Dex,Int,Luk,Atk,Matk`

| 추가 컬럼 | 타입 | 의미 | 비고 |
|---|---|---|---|
| `SetId` | integer | 소속 세트 ID (0 = 세트 없음) | 세트효과 |
| `UpgradeCountMax` | integer | 업그레이드 가능 총 횟수 (주문서 작) | 0 = 업그레이드 불가 |
| `EnhanceMax` | integer | 강화 상한 단계 | 0 = 강화 불가 |
| `OptionPool` | string | 강화표·잠재 풀 선택 키 (`Weapon`/`Armor`/`Acc`) | 비우면 `GearCategory`로 자동 유추 |

> 빈 칸은 전부 기본값(0/"")으로 파싱 — 기존 10개 행을 수정하지 않아도 그대로 로드된다.

### 4.2 `GearSetDataSet.csv` (신규) — 세트효과

```
SetId,SetName,RequireCount,OptionType1,Value1,OptionType2,Value2
1,Pensalir,2,Str,5,,
1,Pensalir,3,Str,10,Atk,3
1,Pensalir,5,AllStat,15,AtkPct,5
```
- 한 세트 = 여러 행 (착용 단계별 1행)
- `GearSetDataLogic:GetDataList(setId)` → `RequireCount` 오름차순 리스트
- **누적 방식**: 5개 착용 시 2셋·3셋·5셋 효과가 **모두** 적용 (메이플 방식)

### 4.3 `GearEnhanceDataSet.csv` (신규) — 강화 단계표

```
Pool,Level,SuccessRate,DestroyRate,Cost,OptionType1,Value1,OptionType2,Value2
Weapon,1,95,0,1000,Atk,2,,
Weapon,2,90,0,2000,Atk,2,,
Armor,1,95,0,1000,Str,2,MaxHp,50
```
- 키 = `(Pool, Level)`
- **N단계 장비의 강화 옵션 = 1~N 행의 합** (단계별 증분을 저장, 누적값이 아님)
- `SuccessRate`/`DestroyRate`/`Cost`는 강화 *실행* 로직용 — 데이터 구조상 같은 행에 두어 밸런싱을 한 파일에서 처리

### 4.4 `GearPotentialOptionDataSet.csv` (신규) — 잠재 옵션 풀

```
Pool,Grade,OptionType,MinValue,MaxValue,Weight
Weapon,Rare,AtkPct,1,3,100
Weapon,Rare,Str,1,3,100
Weapon,Epic,AtkPct,4,6,100
Armor,Rare,Str,1,3,100
```
- `(Pool, Grade)` 별 가중 랜덤 추출 → `MinValue~MaxValue` 사이 값 확정
- 등급은 기존 `GearGradeEnum`(Rare/Epic/Unique/Legendary) **재사용** — 새 enum을 만들지 않는다

---

## 5. 인스턴스 데이터 (DB 직렬화)

### 5.1 `ItemGearStruct` 확장

```
property boolean IsAttached = false      (기존)
property integer Grade = 0               (기존)
property integer EnhanceLevel = 0        (신규) 강화 단계
property integer UpgradeApplied = 0      (신규) 성공한 업그레이드 횟수
property integer UpgradeRemain = -1      (신규) 남은 횟수, -1 = 미초기화(마스터 UpgradeCountMax 사용)
property any Potential = nil             (신규) GearPotentialStruct
```

`UpgradeRemain = -1`을 기본값으로 둔 이유: **기존 세이브에는 이 값이 없다.** `-1`(미초기화)과 `0`(전부 소진)을 구분해야, 이미 보유 중인 장비가 "업그레이드 0회 남음"으로 잘못 잠기지 않는다.

### 5.2 `GearPotentialStruct` (신규 `@Struct`)

```
property integer Grade = 0    -- GearGradeEnum 재사용
property table Lines = {}     -- { {OptionType=integer, Value=number}, ... } 최대 3줄
```

### 5.3 직렬화 포맷

기존 규약(짧은 키 + 콤마 문자열, 기본값이면 키 자체를 생략)을 그대로 따른다. `_DataStorageService`는 과금 대상이고 인벤토리 전체가 JSON 한 덩어리로 저장되므로, **기본값 아이템은 바이트를 전혀 차지하지 않아야 한다.**

| 키 | 포맷 | 기록 조건 |
|---|---|---|
| `'S'` | `GUID,ItemId,Count,EndDate,CreateDate,Lock` | 기존 그대로 |
| `'G'` | `Grade,EnhanceLevel,UpgradeApplied,UpgradeRemain` | 하나라도 기본값이 아닐 때 |
| `'P'` | `Grade,optId1,val1,optId2,val2,optId3,val3` | 잠재가 부여된 경우만 |

**기존 세이브 호환**: 현재 `'G'`는 `"1"`처럼 Grade 하나만 들어있다. 신규 파서는 `strs[1]`을 Grade로 읽고 `strs[2..4]`가 없으면 기본값을 쓰므로 **구세이브가 그대로 로드된다.** `'P'`가 없으면 잠재 없음으로 처리 — 마이그레이션 코드가 필요 없다.

`'P'`를 `'G'`에 합치지 않고 별도 키로 분리한 이유: 잠재는 줄 수가 가변(0~3줄)이라 고정 인덱스 파싱이 깨지고, 잠재 미부여 아이템에서 빈 콤마가 낭비된다.

---

## 6. 소비 계층 변경 — `PlayerStat`

### 6.1 변경 내용

| 메서드 | 변경 |
|---|---|
| `GetEquippedGearDataList()` | **제거** — 정적 데이터만 반환해 P1의 원인 |
| `GetEquipStatBonus(statType)` | `GearStatCalcLogic:GetTotalEquipOptions()` 사용으로 교체 |
| `GetTotalStat(statType)` | `(기본 + flat) × (1 + pct/100)` 적용 |
| `GetAtk()` / `GetMatk()` | 동일하게 flat/pct 분리 적용 |
| `CalcDamage()` | 공식 자체는 유지, 입력만 위 값으로 교체 |

### 6.2 캐싱 (P3 해결 — **필수**)

`CalcDamage()`는 공격마다 호출된다. 장비 4개 시스템 × 착용 부위 수만큼 순회하면 비용이 감당되지 않으므로 **dirty flag 캐싱**을 넣는다.

```
property any cachedOptions = nil      -- GearStatStruct
property boolean statDirty = true

무효화 트리거 (구독):
  InvenAttachNormalGearEvent   장착
  InvenDetachNormalGearEvent   해제
  InvenItemModifiedEvent       강화/업그레이드/잠재 재설정
  PlayerStatChangedEvent       AP 분배
```

캐시는 **서버 권위 값**이며, 클라이언트는 UI 표시용으로 동일 계산을 로컬 수행한다(기존 `@Sync` 패턴 유지).

---

## 7. 서버 권위 경계

기존 프로젝트 원칙(`PROJECT_STATUS.md` §8)을 그대로 따른다.

| 동작 | ExecSpace | 이유 |
|---|---|---|
| 강화 실행 (성공/실패/파괴 판정) | `ServerOnly` | 확률 조작 방지 |
| 업그레이드(주문서) 적용 | `ServerOnly` | 횟수 조작 방지 |
| 잠재 재설정 (옵션 추출) | `ServerOnly` | 랜덤 조작 방지 |
| 비용(메소) 차감 | `ServerOnly` | `PlayerResource` 연동 |
| 결과 표시 · 연출 · 툴팁 | `ClientOnly` | |
| 요청 진입점 | `Server` (RPC) | `senderUserId` 검증 |

랜덤 추출은 **반드시 서버에서** `_UtilLogic:RandomIntegerRange` 로 수행하고, 결과만 클라이언트로 내려보낸다.

---

## 8. 파일 배치 계획

```
Inventory/Core/
├── Enums/
│   └── GearOptionTypeEnum.mlua              [신규]
├── Data/
│   ├── ItemData/ItemGearData.mlua           [수정] SetId/UpgradeCountMax/EnhanceMax/OptionPool
│   ├── ItemStruct/
│   │   ├── ItemGearStruct.mlua              [수정] Enhance/Upgrade/Potential + 직렬화
│   │   ├── GearStatStruct.mlua              [신규] 옵션 번들
│   │   └── GearPotentialStruct.mlua         [신규] 잠재 N줄
│   ├── GearData/
│   │   ├── GearSetData.mlua                 [신규]
│   │   ├── GearEnhanceData.mlua             [신규]
│   │   └── GearPotentialOptionData.mlua     [신규]
│   ├── GearSetDataLogic.mlua                [신규]
│   ├── GearEnhanceDataLogic.mlua            [신규]
│   ├── GearPotentialOptionDataLogic.mlua    [신규]
│   └── DataSet/
│       ├── ItemGearDataSet.csv              [수정] 컬럼 4개 추가
│       ├── GearSetDataSet.csv               [신규] + .userdataset
│       ├── GearEnhanceDataSet.csv           [신규] + .userdataset
│       └── GearPotentialOptionDataSet.csv   [신규] + .userdataset
├── Logic/
│   └── GearStatCalcLogic.mlua               [신규] 최종 스탯 단일 진입점
└── PlayerStat.mlua                          [수정] 계산 위임 + 캐싱
```

신규 DataSet Logic 3종은 기존 `DataSetLogic`을 상속하고 `DataLoadLogic`의 로드 순서에 등록해야 한다(`ItemGearDataLogic`과 동일 패턴).

---

## 9. 구현 순서 (권장)

각 단계가 **그 자체로 동작하는 상태**로 끝나도록 쪼갰다.

| # | 단계 | 산출물 | 검증 | 상태 |
|---|---|---|---|---|
| 1 | 계산 계층 골격 | `GearOptionTypeEnum`, `GearStatStruct`, `GearStatCalcLogic` (기본 스탯만 합류) | 기존과 **동일한** 스탯/데미지가 나오는지 | ✅ |
| 2 | `PlayerStat` 위임 + 캐싱 | P1·P3 해소 | 장비 착용/해제 시 스탯 갱신 | ✅ |
| 3 | 업그레이드 | `ItemGearStruct` 필드 + 직렬화 + 주문서 적용 | 구세이브 로드 정상 | ✅ |
| 4 | 강화 | `GearEnhanceDataSet` + 강화 실행 로직 | 단계별 스탯 증가 | ⬜ |
| 5 | 잠재옵션 | `GearPotentialStruct` + 옵션 풀 추출 | 재설정 시 옵션 변동 | ⬜ |
| 6 | 세트효과 | `GearSetDataSet` + 착용 수 집계 | 2셋/3셋 경계 | ⬜ |
| 7 | UI | 툴팁(옵션 출처별 표기) · 강화/잠재 창 | `msw-ui-system` | ⬜ |

### 1~2단계 구현 결과 (2026-07-25)

**신규 파일**

| 파일 | 역할 |
|---|---|
| `Inventory/Core/Enums/GearOptionTypeEnum.mlua` | 옵션 타입 enum + flat↔pct 매핑 + AllStat 전개 테이블 |
| `Inventory/Core/Data/ItemStruct/GearStatStruct.mlua` | 옵션 번들 (Flat/Pct 분리 저장, `Resolve`) |
| `Inventory/Core/Logic/GearStatCalcLogic.mlua` | 최종 스탯 단일 진입점 + 3~6단계 seam 4개 |
| `Inventory/Core/Events/PlayerGearChangedEvent.mlua` | 캐시 무효화 신호 (**서버·클라 양쪽** 발송) |

**수정 파일**

| 파일 | 변경 |
|---|---|
| `PlayerStat.mlua` | `GetEquippedGearDataList` 제거 → `GearStatCalcLogic` 위임 + dirty-flag 캐싱 |
| `PlayerInventory.mlua` | `NotifyGearChanged()` 헬퍼 + 장착 테이블 변경 지점 5곳에서 호출 |
| `DataLoadLogic.mlua` | `_GearOptionTypeEnum:Init()` 등록 |

**설계 대비 추가된 것 — 서버 측 캐시 무효화**

설계 §6.2는 캐시 무효화를 기존 인벤토리 이벤트 구독으로 계획했으나, 구현 중 확인한 결과 `InvenAttachNormalGearEvent` / `InvenDetachNormalGearEvent` / `InvenInvalidateEvent`는 **전부 `@ExecSpace("Client")` 응답 경로에서만 발송**된다. 데미지 계산은 서버에서 일어나므로, 그대로 뒀다면 **서버 캐시가 영원히 갱신되지 않아 장비를 바꿔도 데미지가 안 변하는 silent bug**가 됐다.

→ 양쪽에서 발송되는 `PlayerGearChangedEvent`를 신설하고, `AttachedNormalGearItems`를 실제로 변경하는 5개 지점에서 발송한다:

| 지점 | ExecSpace |
|---|---|
| `Inner_AttachNormalGear` | ServerOnly |
| `Inner_DetachNormalGear` | ServerOnly |
| `AttachNormalGearInClient` | ClientOnly |
| `DetachNormalGearInClient` | ClientOnly (테이블 변경 **직후** — 뒤에 early return 3개가 있어 함수 끝은 안전하지 않음) |
| `SyncInitGearItems` | Client (최초 동기화) |

3~6단계의 강화/업그레이드/잠재 시스템도 값 변경 후 이 이벤트를 보내거나 `PlayerStat:InvalidateEquipStat()`을 직접 호출하면 된다.

**검증 로그** (`maker_execute_script`로 서버에서 무기 지급 → 장착)

```
[GearVerify] BEFORE equip : Atk=5  Str=4 dmg=5
[PlayerStat] equip stat rebuilt (server=true)  : Atk+15     ← 서버 캐시 무효화·재계산
[PlayerStat] equip stat rebuilt (server=false) : Atk+15     ← 클라 캐시 무효화·재계산
[GearVerify] AFTER equip  : Atk=20 Str=4 dmg=20
```

- 장착 전 `Atk=5 / dmg=5` — 변경 전 동작(`PROJECT_STATUS.md` §10 "데미지 5")과 **정확히 일치** → 무회귀 확인
- 장착 후 `Atk = BaseAtk(5) + 장비(15) = 20`, `dmg = floor(20 × (100+4.8)/100) = 20` — 공식대로 산출
- 빌드 에러 0

**풀 장비(10부위) 검증** — 기본 장비 지급 버그 수정 후 재측정

```
[Verify] equipped count=10
[PlayerStat] equip stat rebuilt (server=true) : Str+11 Dex+5 Luk+2 Atk+20
[Verify] STR=15 DEX=9 INT=4 LUK=6 Atk=25 Matk=5 dmg=29
```

`ItemGearDataSet.csv` 10행 합계와 대조 — 전 항목 일치:

| 옵션 | CSV 합계 | 기본값 | 최종 | 검증 |
|---|---|---|---|---|
| Str | 2+1+2+3+2+1 = 11 | 4 | 15 | ✅ |
| Dex | 2+1+1+1 = 5 | 4 | 9 | ✅ |
| Int | 0 | 4 | 4 | ✅ |
| Luk | 1+1 = 2 | 4 | 6 | ✅ |
| Atk | 15+5 = 20 | 5 | 25 | ✅ |
| Matk | 0 | 5 | 5 | ✅ |

데미지 = `floor(25 × (100 + (15 + 9×0.2)) / 100)` = `floor(25 × 1.168)` = **29** ✅

### 부수 발견 — 기본 장비 지급 실패 (수정 완료)

1~2단계 검증 중 인벤토리가 완전히 비어 있는 것을 발견했다. 원인은 **초기화 순서 + 부분 커밋** 2중 결함:

1. `InventoryUILogic.HandleUserEnterEvent`가 공용 CSV 로드만 기다리고 **플레이어 본인의 `PlayerInventory.InitSyncEnd`는 안 기다림** → `ItemFactoryLogic`이 `User_NotInitializedDB`로 거부
2. `PlayerJob.UnlockJob`이 **직업 해금을 먼저 커밋**하고 장비를 나중에 지급 → 지급 실패해도 해금은 저장되어 `IsJobLockedAll()`이 false, **재시도 영구 불가**

또한 실패 로그가 `log(resultStruct.FailInfo.Message)`였는데 이 필드는 `IsValidData`에서만 채워져 가드 거부 시 `nil`만 출력 → 버그가 보이지 않았다.

**수정**: `WaitForInventoryReady`(대기) + `EnsureDefaultGear`/`HasAnyGearItem`(멱등 복구) + 실패 로그에 에러 코드 포함. 상세는 `PROJECT_STATUS.md` §7.

---

### 3단계 구현 결과 (2026-07-25) — 업그레이드

**신규 파일**

| 파일 | 역할 |
|---|---|
| `Data/GearData/GearUpgradeData.mlua` | 풀 1개의 업그레이드 1회분 옵션 + 성공률 + 비용 |
| `Data/GearUpgradeDataLogic.mlua` | `GearUpgradeDataSet` 로더 (Pool 키) |
| `Data/DataSet/GearUpgradeDataSet.csv` + `.userdataset` | 풀별 업그레이드 테이블 |
| `Logic/GearUpgradeLogic.mlua` | 서버 권위 업그레이드 실행 + 클라 동기화 |

**수정 파일**

| 파일 | 변경 |
|---|---|
| `ItemGearData.mlua` | `UpgradeCountMax` / `OptionPool` 파싱 + `GetOptionPool()`(카테고리 폴백) |
| `ItemGearDataSet.csv` | 컬럼 2개 추가 (무기 7작 / 방어구 5작 / 장신구 3작) |
| `ItemGearStruct.mlua` | `EnhanceLevel`·`UpgradeApplied`·`UpgradeRemain` + 직렬화 + `GetUpgradeRemain()` |
| `GearStatCalcLogic.mlua` | `Accumulate_Upgrade` 구현 |
| `DataLoadLogic.mlua` | `_GearUpgradeDataLogic:Load()` 등록 |

**`'G'` 직렬화 — 확정 레이아웃**

`"Grade,EnhanceLevel,UpgradeApplied,UpgradeRemain"`. `EnhanceLevel`(4단계용)은 **지금 슬롯만 예약**해 두었다 — 나중에 끼워 넣으면 인덱스가 밀려 그 사이에 저장된 세이브가 전부 깨지기 때문. 실측된 동작:

| 아이템 상태 | 기록되는 값 |
|---|---|
| 손대지 않음 (Grade만 있음) | `G=3` — **기존과 동일한 단축형** |
| 3회 업그레이드된 무기 | `G=4,0,3,4` |
| Grade 0 · 전부 기본값 | 키 자체 미기록 |

구세이브(`G="1"`)는 인덱스 2~4가 없으면 기본값으로 폴백하므로 **마이그레이션 코드 불필요**. 왕복 테스트 `restored=9/9` 확인.

**검증 로그**

```
[UpgradeTest] pool=Weapon rate=100 cost=1000 optionCount=1
[UpgradeTest] BEFORE : Atk=25 dmg=28 meso=25000
[GearUpgrade] pool=Weapon roll=50 rate=100 success=true applied=1 remain=6
[UpgradeTest] attempt 1 -> Atk=27 dmg=30 meso=24000
[UpgradeTest] attempt 2 -> Atk=29 dmg=32 meso=23000
[UpgradeTest] attempt 3 -> Atk=31 dmg=35 meso=22000
-- 세이브/로드 왕복 후 --
[Reload] items=9 equipped=9 weaponUpgradeApplied=3 remain=4 Atk=31 dmg=35
```

업그레이드당 Atk +2 / 메소 -1000 / remain 1 감소, **재접속 후에도 보존**.

**구현 중 부딪힌 것 — `UserDataRow:GetItem`은 없는 컬럼에 에러를 낸다**

`GetItem("OptionType3")`이 nil을 반환할 거라 가정하고 옵션 슬롯을 4개까지 순회했더니 `[LEA-3011] NotFound`가 났다. CSV 헤더에 없는 컬럼은 **조회 자체가 에러**다. → `MaxOptionColumns`를 CSV 헤더와 일치(2)시켰고, 슬롯을 늘리려면 CSV 컬럼 쌍 추가 + 이 값 증가가 **함께** 필요하다고 주석에 명시.

**의도된 한계 — 풀당 업그레이드 종류 1개**

`ItemGearStruct`는 `UpgradeApplied`(횟수)만 저장하므로 최종 보너스는 `풀 옵션 × 횟수`다. 즉 **한 풀에서는 모든 업그레이드가 같은 옵션을 준다.** 주문서 종류를 여러 개 두려면 어떤 주문서를 몇 번 썼는지 인스턴스에 저장해야 하고, 그만큼 DB가 커진다. 설계 §5.1의 선택을 그대로 따랐다.

**§11 미결정 항목 중 확정한 것**

"업그레이드 실패 시 횟수 소모" → **소모**(메이플 주문서 방식). `GearUpgradeLogic.ConsumeCountOnFailure` 프로퍼티 하나로 뒤집을 수 있게 해 두었다. 메소는 굴림 전에 차감하므로 실패해도 비용은 나간다.

**아직 없는 것**: 업그레이드 UI(버튼/결과 연출). 현재는 `_GearUpgradeLogic:RequestUpgradeGear(guid)` 호출로만 동작한다 — 7단계(UI)에서 붙인다.

**1~2단계가 이 설계의 핵심 투자다.** 기능은 하나도 안 늘지만, 이걸 먼저 하지 않으면 3~6단계에서 매번 `PlayerStat`을 뜯어야 한다.

---

## 10. 확장 레시피 (설계 검증)

새 요구가 들어왔을 때 무엇을 건드리는지 — 손대는 범위가 작을수록 설계가 옳다.

| 새 요구 | 작업 |
|---|---|
| 잠재에 "크리티컬 확률" 추가 | enum에 `CritRate=41` 추가 → `GearPotentialOptionDataSet.csv`에 행 추가 → 데미지 공식에 곱셈 항 1줄 |
| 신규 세트 "루타비스 5종" | `ItemGearDataSet.csv`의 `SetId` 지정 + `GearSetDataSet.csv` 행 추가. **코드 변경 없음** |
| 강화 20단계까지 확장 | `GearEnhanceDataSet.csv` 행 추가 + 해당 장비 `EnhanceMax` 수정. **코드 변경 없음** |
| 잠재 "에디셔널(추가 잠재)" | `ItemGearStruct`에 `Potential2` 필드 + `'P2'` 키. `GetItemOptions`에 합류 1줄 |
| 장비에 "잠금/봉인" 상태 | `ItemStruct.Lock` 이미 존재 — 재사용 |
| 스탯을 UI 툴팁에 출처별 표시 | `GetItemOptions`를 출처별로 나눠 반환하는 오버로드 추가 (구조 변경 없음) |

---

## 11. 미결정 사항 (구현 전 확정 필요)

| 항목 | 선택지 | 비고 |
|---|---|---|
| 강화 실패 페널티 | 유지 / 단계 하락 / 파괴 | `GearEnhanceDataSet.DestroyRate` 컬럼은 미리 확보해둠 |
| 잠재 줄 수 | 고정 3줄 / 등급별 가변 | 구조는 가변(`Lines` 배열) 지원 |
| 잠재 등급 상승 | 재설정 시 확률적 승급 / 별도 아이템 | |
| 업그레이드 실패 시 횟수 소모 | 소모 / 미소모 | `UpgradeRemain` 차감 시점 결정 |
| 세트효과 판정 기준 | 착용 개수 / 서로 다른 부위 개수 | 같은 부위 중복 착용 불가라면 동일 |

이 5개는 **밸런싱 결정**이라 데이터 구조에는 영향이 없다 — 전부 CSV 값과 실행 로직에서 흡수된다. 구현 3~5단계 진입 시점에 정하면 된다.
