> ⚠️ **폐기됨 (Discarded) — 2026-07-25**
> 이 GDD는 "메이플 방치" 오프라인 방치형(Idle) RPG를 기획했으나, 실제 개발은 이 방향과 무관하게
> **실시간 액션 컴뱃 RPG**(전투/스탯/장비/포탈 이동/UI 관리 시스템)로 진행되었습니다.
> 워크스페이스에 이 GDD의 로드맵 항목(IdleRewardManager, 오프라인 보상 정산 등)이 구현된 흔적이 없어
> 사용자 확인 하에 폐기하고 Archive로 이동합니다. 이 프로젝트의 현재 진행 상황은
> 프로젝트 루트의 `PROJECT_STATUS.md`를 참고하세요.

# 메이플 방치 (가제) — 올드스쿨 메이플스토리 감성 × 방치형(Idle) RPG design doc (GDD)

> 🔖 **AI note — resuming?** 새 세션에서 이 문서를 이어서 작업한다면 먼저 `msw-planning` 스킬을 로드하고 그 resume 플로우(`Archive/As-built.md` 읽기 → 상태 재구성 → 정합성 확인)를 따르세요 — 이 문서만 보고 바로 구현에 들어가지 마세요.
> Last updated: 2026-07-21 / Stage: Phase 1 upcoming

## 1. One-line concept
> "옛날 메이플스토리(구 메이플) 감성의 사이드뷰 사냥터에서, 접속하지 않은 동안에도 '대리 사냥'으로 메소·경험치가 쌓이는 PC 싱글 방치형 RPG."

## 2. Key decisions (immutable baseline)
| Item | Decision | Notes |
|---|---|---|
| Camera/map mode | **TileMap (MapleTile, `TileMapMode = 0`)** | Body = `RigidbodyComponent`, 지형 = `FootholdComponent`. 프로토타입은 `map/map01.map`이 이미 MapleTile이면 그대로 사용, 아니면 사용자가 Maker에서 Switch |
| Player | DefaultPlayer 기반 | 이동/점프는 msw-defaultplayer 기본값에서 시작, 후속 Phase에서 스탯 연동 |
| Session length | 짧게(수 분) 접속 → 배치 후 이탈, 재접속 시 정산 | 세션 자체보다 "접속→배치→이탈" 사이클이 핵심 |
| Player count | 솔로(PC 싱글), 비동기 | `@Sync` 불필요 — 서버 권위 오프라인 계산만 있으면 됨 |
| Priority | 향수 자극(비주얼/톤) + 오프라인 보상 루프의 신뢰성 우선, 콘텐츠량은 후순위 | |

## 3. Core loop (one session)
```
접속 → (첫 접속 시) 시작 마을 등장, 사냥터로 이동
   → 사냥터에서 캐릭터를 "자동 사냥 상태"로 배치
   → 접속 종료(이탈 시각 서버 기록)
   ─── 오프라인 시간 경과 ───
   → 재접속 → 경과시간 × 사냥효율로 메소/경험치 일괄 정산·지급
   → 정산 보상으로 장비 강화/레벨업 → 사냥효율 상승
   → (반복) 다시 사냥터에 배치하고 이탈
```
승패 조건 없음 — 방치형답게 "성장 곡선을 얼마나 잘 유지하는가"가 목표.

## 4. Core systems

- **Player**: DefaultPlayer 기반. 스탯은 레벨(공격력 비례)만 최소 보유. 이동/점프는 마을·사냥터 이동용으로만 사용(방치형이라 전투 중 조작은 없음).
- **Enemy(사냥터 몹)**: 달팽이/스노우캣급 최약체 몹 1종으로 시작. 자동 전투는 별도 애니메이션 없이 "존재 → 일정 시간마다 처치 판정" 정도의 단순 시뮬레이션(실시간 전투 애니메이션은 Phase 3+로 미룸).
- **성장(Growth)**: 레벨(경험치 누적) + 장비 강화(간단한 강화 수치 하나). 강화가 사냥효율(초당 메소/경험치)에 곱연산으로 반영.
- **보상(Reward)**: 오프라인 정산 = `min(경과시간, 오프라인 보상 상한) × 사냥효율`. 상한은 어뷰징 방지용(예: 8~12시간).
- **난이도/스폰**: Phase 1은 몹 1종 고정 스폰(리스폰 타이머만). 웨이브/다종 몹은 후속 Phase.
- **UI**: 사냥 배치 버튼, 오프라인 보상 정산 팝업("접속 안 한 동안 OOO메소를 벌었습니다"), 강화 버튼, 최소한의 HUD(레벨/메소).

## 5. System ↔ MSW mapping (real implementation)
| Game system | MSW implementation |
|---|---|
| 오프라인 시간 계산·정산 로직 | `@Logic` (예: `IdleRewardManager`) — `_DataStorageService`로 마지막 접속 시각 저장, `OnBeginPlay`에서 현재시각과 비교해 정산 |
| 저장(마지막 접속 시각, 레벨, 메소, 강화 수치) | `_DataStorageService` (key-value 영속 저장) |
| 플레이어 이동 | `RigidbodyComponent` + DefaultPlayer (msw-defaultplayer) |
| 사냥터 몹(리스폰·존재 판정) | 몹 `.model` (Static/단순 스폰) + 리스폰 타이머는 map-entity `@Component` |
| 사냥 배치("이 몹에 캐릭터 대리 배치") | 사냥터 map-entity `@Component` — 배치 시작 시각 기록 |
| 강화(장비 성장) | 별도 로직 없이 저장된 강화 수치 하나를 사냥효율 계산식에 곱연산 반영 |
| 데이터(몹 처치당 메소/경험치, 강화 비용·효과) | UserDataSet — Phase 1은 하드코딩 가능, 값이 늘면 이관(§7 참고) |
| UI(오프라인 보상 팝업, HUD, 강화 버튼) | `.ui` + UIBuilder (msw-ui-system) |
| 시작 마을 비주얼(발판·소품·NPC) | `.map`(MapBuilder) + `.model`(ModelBuilder) — 소품 1회성은 인라인, 반복 배치(나무/풀 등)는 model+modelId |

## 6. Roadmap (Phases)

### Phase 1 — "마을에서 사냥터로 이동하고, 배치하면 사라졌다가 정산되어 돌아온다"
- ✅ `map01.map`의 `TileMapMode` 확인 — MapleTile(0) 확인됨 (Body = RigidbodyComponent, 그대로 사용)
- 🟡 시작 마을 지형/비주얼 구성 — 사용자가 Maker에서 Foothold(X -50.85~61.65, Y -3.02, 양끝 절벽) + 배경/타일 페인팅 완료. NPC(`TrainingInstructor`, X=-45)는 배치했으나 부두/훈련소 느낌 소품은 아직 미배치 — 폴리시 필요
- ✅ 사냥터 지형 구성 — 같은 발판 위에 달팽이 3마리(`Snail`, `Snail_2`, `Snail_3`, X=-28/-14/0) 배치, `play`+`screenshot`으로 정상 착지·배회 확인
- ✅ DefaultPlayer 이동/점프 동작 확인 — `keyboard_input`(→ 방향키)로 실제 이동 확인, 지형에 정상 정렬됨
- ⬜ "사냥 배치" 상호작용(NPC 대화 또는 트리거) — 배치 시작 시각을 `_DataStorageService`에 저장
- ⬜ `IdleRewardManager`(@Logic) — 접속 시 마지막 배치 시각 대비 경과시간 계산, 오프라인 보상 상한 적용
- ⬜ 오프라인 보상 정산 팝업 UI (`.ui`) — 정산 메소/경험치 표시
- ⬜ 정산 결과를 메소/경험치에 실제 반영 + `_DataStorageService`에 갱신 저장
- ⬜ 시작 마을 샘플/플레이스홀더 엔티티 제거 (실제 맵 조사 후 식별 — 이름 고정 가정 금지)

### Phase 2 — "성장이 사냥효율에 반영된다"
- ⬜ 레벨/경험치 시스템 (경험치 누적 → 레벨업 → 사냥효율 상승)
- ⬜ 장비 강화(간단 수치 1개) — 강화 비용 지불 → 사냥효율 곱연산 반영
- ⬜ 최소 HUD (레벨, 보유 메소 상시 표시)
- ⬜ 강화 UI (버튼 + 결과 피드백)

### Phase 3+ — "콘텐츠 다양화·난이도"
- ⬜ 몹 다종화 + 사냥터 다중화(맵 추가)
- ⬜ 실시간 전투 비주얼(간단 자동 공격 애니메이션·이펙트)
- ⬜ 강화 실패/확률 요소, 추가 성장 축(스킬 등)

## 7. Data-driven (if applicable)
Phase 1~2는 몹 처치당 메소/경험치, 강화 비용·효과 배율을 하드코딩해도 무방. 몹 종류·강화 단계가 늘어나기 시작하는 **Phase 3 진입 시점**에 UserDataSet(CSV)으로 이관하는 것을 로드맵 목표로 추가 예정 — "밸런스 조정은 코드 수정 없이 데이터만 바꿔서" 원칙.

## 8. Decided / deferred items
| Item | Status |
|---|---|
| 맵타입 = MapleTile, Body = RigidbodyComponent | Decided |
| PC 싱글, 비동기(오프라인 계산) | Decided |
| 오프라인 보상 상한 시간 | Deferred → Phase 1 구현 시 확정 (예: 8~12시간 중 선택) |
| 게임 정식 타이틀 | Deferred → 가제 "메이플 방치" 사용 중, 추후 확정 |
| 실시간 전투 비주얼(공격 애니메이션) | Deferred → Phase 3 |
| 모바일 지원 | Deferred → PC 검증 후 재검토 |

## 9. Plan changes (revision log)
| When | Type | What changed | Reason | Impact |
|---|---|---|---|---|
| — | — | (아직 변경 없음) | — | — |
| 2026-07-25 | Discard | 방치형(Idle) 컨셉 전체 폐기 | 실제 개발이 실시간 액션 컴뱃 RPG(PROJECT_STATUS.md)로 진행되어 이 GDD와 무관해짐 | Docs/에서 Archive/로 이동, 신규 GDD 재작성 없음(사용자 결정) |
