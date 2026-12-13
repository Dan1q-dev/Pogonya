# Искусственный интеллект и агенты (Unreal Engine 5.8 · Pure Blueprints)

Вся система ИИ и агентов реализована **на чистых Blueprint и встроенных ассетах UE 5.8** в [Content/Pogonya/AI](../Content/Pogonya/AI) (**27 ассетов**, **0 изменений в C++**). При старте матча свободные слоты до четырёх участников автоматически заполняются ботами (`bBot = true`), а по периметру двора **«Сектор 04»** движется фоновая толпа из **10 рабочих ночной смены** на базе **Mass AI Crowd**.

---

## 1. AIController, Behavior Tree, Blackboard, Decorators и Services

- **`BP_PogonyaAIController`** (наследует `AAIController`) автоматически подключается к `BP_PogonyaCharacter` (`AutoPossessAI = PlacedInWorldOrSpawned`) и запускает **`BT_Hunter`** (`01_Start_BehaviorTree`) с памятью **`BB_Hunter`** (12 ключей: `SelfActor`, `TargetActor`, `LastKnownLocation`, `MoveLocation`, `PatrolLocation`, `CoverLocation`, `AttackLocation`, `HasLineOfSight`, `InvestigatingNoise`, `GuardPostClaimed`, `PatrolIndex`, `PatrolDirection`).
- **Кастомные Blueprint-декораторы (`BTDecorator_BlueprintBase`):**
  - **`BTD_IsBotActive`** — активирует BT только для живых ботов во время раунда (`bBot && !bOut && bStarted && !bFinished`).
  - **`BTD_IsHunter`** — разделяет дерево на ролевые подветки Гонщика (`bHunter == true`) и Беглецов (инверсия `bInverseCondition = true`, `FlowAbortMode = Self`).
  - **`BTD_CanChaseTarget`** — разрешает преследование только при наличии палки (`bStick`), живой цели (`!Target.bOut`) и дистанции `<= MaxChaseDistance` (`3800 см`).
- **Кастомные Blueprint-сервисы (`BTService_BlueprintBase`):**
  - **`BTS_HunterCombat`** (`0,25 с`) — удерживает спринт гонщика (`610 см/с`), мгновенно хватает палку рядом, снимает выбывшие цели, захватывает ближайшего беглеца и наносит `GraphAttack` **на бегу** при сближении `<= 185 см`.
  - **`BTS_RunnerBrain`** (`0,30 с`) — управляет тактикой беглецов на динамическом NavMesh: спринт (`570 см/с`), мгновенный `GraphInteract` у ключа/ворот, бегство от гонщика (`< 760 см` → безопасная NavMesh-точка), охота за ключом и побег к воротам `(0, 2550)`.
- **`BT_Hunter`** — две ролевые ветки под корневым `Selector`:
  - **Ветка A (Гонщик, 6 приоритетов):**
    1. **Подбор палки:** `BTT_FindNearestPickup` → `MoveTo(MoveLocation)` → `BTT_InteractPickup` (`GraphInteract`).
    2. **Погоня и атака:** `BTD_CanChaseTarget` → `RunEQS(EQS_FindAttackPos)` *(с `ForceSuccess`)* → динамический `MoveTo(TargetActor, bTrackMovingGoal=true)` → `BTT_AttackTarget`.
    3. **Расследование стимула:** `InvestigatingNoise` → `MoveTo(LastKnownLocation)` → `RunEQS(EQS_FindCover)` *(с `ForceSuccess`)* → `BTT_ClearInvestigation`.
    4. **Патрулирование маршрута:** `BTT_GetNextPatrolPoint` → `MoveTo(PatrolLocation)` → `BTT_NotifyPatrolArrival`.
    5. **Дежурство на посту КПП (Smart Object):** `BTT_UseGuardPost` (`Find → Claim → MoveTo → Watch → Release`).
    6. **Свободный обход NavMesh:** `BTT_FindRandomPoint` → `MoveTo(MoveLocation)`.
  - **Ветка B (Беглецы, NavMesh):** `BTS_RunnerBrain` → динамический `MoveTo(MoveLocation, bObserveBlackboardValue=true)` → `BTT_InteractPickup`.

---

## 2. AI Perception: Sight, Hearing, Touch, Prediction и `LastKnownLocation`

Компонент **`AIPerception`** в `BP_PogonyaAIController` (`02_Perception_Sight_Hearing_Touch_Prediction`) настроен на **4 сенсора**:

| Сенсор | Параметры | Источник стимулов |
| --- | --- | --- |
| **Sight** (доминирующий) | `SightRadius = 2600 см`, `LoseSightRadius = 3100 см`, `95°`, `AutoSuccess = 450 см`, `MaxAge = 6 с` | `UAIPerceptionStimuliSourceComponent` на `BP_PogonyaCharacter` (фильтр живых беглецов) |
| **Hearing** | `HearingRange = 1600 см`, `MaxAge = 5 с` | Граф `11_AI_Perception_Noise` (`EmitFootstepNoise` → `ReportNoiseEvent` при беге) |
| **Touch** | `MaxAge = 3 с` | Граф `11_AI_Perception_Noise` (`ReceiveHit` → `ReportTouchEvent`) |
| **Prediction** | `MaxAge = 4 с`, прогноз на `1,5 с` вперёд | `RequestPredictionEvent` при потере прямой видимости (`SuccessfullySensed = false`) |

При обнаружении обновляются `TargetActor`, `LastKnownLocation`, `HasLineOfSight = true`, `InvestigatingNoise = true`. При потере видимости запускается прогноз и гонщик проверяет последнюю известную позицию.

---

## 3. Патрульный маршрут (`BP_PatrolRoute`: `Loop` и `Return`)

Актор **`AI_BP_PatrolRoute_Sector04`** (`BP_PatrolRoute` + `SplineComponent`, 6 контрольных точек по двору) поддерживает два режима обхода:

- **`Loop`** (`bReturnMode = false`): циклический обход `0 → 1 → 2 → 3 → 4 → 5 → 0`.
- **`Return`** (`bReturnMode = true`): возвратный обход «туда-обратно» `0 → 5 → 4 → ... → 0` через смену `PatrolDirection = ±1`.
- События **`OnPatrolPointEnter`** и **`OnPatrolPointExit`** вызываются задачами `BTT_GetNextPatrolPoint` и `BTT_NotifyPatrolArrival`.

---

## 4. Dynamic NavMesh, `NavArea_Obstacle` и EQS

- В `Config/DefaultEngine.ini` включена динамическая перестройка навигации (`RecastNavMesh`, `RuntimeGeneration = Dynamic`), а на уровне `L_Sector04` размещены `AI_NavMeshBounds_Sector04`, `AI_NavModifier_ObstacleZone` и **`AI_BP_ObstacleZone`** (барьер с `NavModifierComponent` → `NavArea_Obstacle`).
- Контекст **`EQC_TargetPlayer`** (`EnvQueryContext_BlueprintBase`) возвращает `TargetActor` из Blackboard.
- **`EQS_FindCover`** (`Donut` + `Trace` скрыто от игрока + `Distance` + `Pathfinding`) и **`EQS_FindAttackPos`** (`SimpleGrid` вокруг цели + `Trace` видимость + `Distance` + `Pathfinding`) вызываются напрямую из `BT_Hunter` узлами `BTTask_RunEQSQuery`.

![L_Sector04: Dynamic RecastNavMesh, BP_ObstacleZone и ZoneGraph](Images/ai-navmesh-zonegraph.jpg)

---

## 5. Smart Object: пост охраны у КПП (`SO_GuardPost` + `BP_GuardPost`)

Перед будкой охраны **`CONTROL`** размещён **`AI_BP_GuardPost_SmartObject`** (`BP_GuardPost` со `SmartObjectComponent` → `SO_GuardPost`, слот `GuardWatchSlot`, тег `AI.GuardPost`). Задача **`BTT_UseGuardPost`** выполняет полный жизненный цикл:

`FindSmartObjectsInActor` → `MarkSmartObjectSlotAsClaimed` → `MoveLocation` → дежурство → `MarkSmartObjectSlotAsFree`.

![Пост охраны Smart Object BP_GuardPost (SO_GuardPost) у КПП CONTROL](Images/ai-guardpost-smartobject.jpg)

---

## 6. Mass AI Crowd: Zone Graph, Entity Config, Mass Spawner и State Tree

- **Zone Graph (`Config/DefaultPlugins.ini` + `AI_ZoneShape_CrowdLoop`):** профиль полосы **`Sector04_CrowdLane`** (2×2 встречные полосы по `130 см`, итого 4 полосы в `ZoneGraphData`), теги `Crowd` (bit 0), `Pedestrian` (bit 1), `Danger` (bit 2).
- **State Tree (`ST_CrowdWorker`, `MassStateTreeSchema`, `ReadyToRun = true`):** состояния `WanderAlongLane` (`FMassZoneGraphFindWanderTarget` + `FMassZoneGraphPathFollowTask`) ⇄ `IdlePause` (`FMassZoneGraphStandTask`, 2 с).
- **Entity Config (`DA_CrowdWorkerConfig`, 10 трейтов):** `MassLODCollector`, `MassSimulationLOD`, `MassAssortedFragments`, `MassCrowdMember`, `MassCrowdVisualization` (`BP_CrowdWorkerVisual` — сегментированная модель рабочего ночной смены с капсульной коллизией `WorkerCollision` (`Block Pawn`), плавным поворотом по ходу движения (`TG_PostUpdateWork` + `RInterpTo`) и процедурной анимацией шага рук и ног `HipL/R`, `ShoulderL/R`), `MassMovement` (`bIsCodeDrivenMovement = true`, `150–180 см/с`), `MassZoneGraphNavigation`, `MassSteering`, `MassObstacleAvoidance`, `MassSmoothOrientation`, `MassStateTree`.
- **Обход игрока (`DA_PlayerObstacleConfig`):** на `BP_PogonyaCharacter` добавлен `MassAgentComponent` с `MassNavigationObstacleTrait` и односторонней синхронизацией **`ActorToMass`** — рабочие толпы обходят игрока и ботов, не мешая управлению персонажами.
- **Живая проверка (`AI_MassSpawner_CrowdWorkers`):** в симуляции UE 5.8 спавнятся и активно движутся **10 из 10 рабочих** (`10/10` анимация шага, `10/10` коллизия `Pawn`, `0` предупреждений EQS, `31/31` автотестов PASS).

![Живая симуляция: 10 рабочих Mass AI идут по полосам ZoneGraph в Секторе 04](Images/ai-mass-crowd.jpg)

---

## 7. Навигация и резервный обход беглецов (`BTS_RunnerBrain`, `09_Bot_Decision` и `10_Bot_Steering`)

В основном раунде боты-беглецы используют **ветку B в `BT_Hunter`** (`BTS_RunnerBrain` + `MoveTo` по динамическому `RecastNavMesh`), обходя контейнеры, барьеры и рабочих без застреваний. В самом `BP_PogonyaCharacter` также сохранены модульные резервные графы (активируются при отсутствии `BP_PogonyaAIController`):

- **`09_Bot_Decision`** (каждые `0,35 с`): поиск ключа → движение к `ExitLocation` при наличии ключа или открытых воротах → уклонение от гонщика (`< 650 см` → отход на `+700 см`).
- **`10_Bot_Steering`**: **8 сферических трассировок** (`SphereTraceSingle`, радиус `40 см`, длина `200 см`, углы `0°, ±35°, ±70°, ±110°, +160°`) с весовой формулой:

```text
Score = (Hit ? Hit.Time * 0.7 : 1.5) + Dot(Dir, Desired) * 0.5
```

| Дерево решений беглецов (`09_Bot_Decision`) | 8-лучевой обход (`10_Bot_Steering`) |
| --- | --- |
| ![Блок-схема 09_Bot_Decision](Images/bot-decision.jpg) | ![Схема 8 лучей и формула оценки в 10_Bot_Steering](Images/bot-steering.jpg) |

---

## Полный список 27 чистых ИИ-ассетов (`Content/Pogonya/AI`)

| Категория | Ассеты |
| --- | --- |
| **Контроллер, BT, BB, Decorators** | `BP_PogonyaAIController`, `BT_Hunter`, `BB_Hunter`, `BTD_IsBotActive`, `BTD_IsHunter`, `BTD_CanChaseTarget` |
| **Сервисы BT (Services)** | `BTS_HunterCombat`, `BTS_RunnerBrain` |
| **Задачи BT (Tasks)** | `BTT_FindNearestPickup`, `BTT_InteractPickup`, `BTT_AttackTarget`, `BTT_ClearInvestigation`, `BTT_GetNextPatrolPoint`, `BTT_NotifyPatrolArrival`, `BTT_UseGuardPost`, `BTT_FindRandomPoint` |
| **EQS и навигация** | `EQC_TargetPlayer`, `EQS_FindCover`, `EQS_FindAttackPos`, `BP_PatrolRoute`, `BP_ObstacleZone` |
| **Smart Object** | `SO_GuardPost`, `BP_GuardPost` |
| **Mass AI Crowd и State Tree** | `BP_CrowdWorkerVisual`, `ST_CrowdWorker`, `DA_CrowdWorkerConfig`, `DA_PlayerObstacleConfig` |

[Архитектура UE5](Blueprints.md) · [Графика](Art.md) · [Назад к README](../README.md)
