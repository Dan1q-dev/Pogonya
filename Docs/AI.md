# Искусственный интеллект и агенты (Unreal Engine 5.8 · Pure Blueprints)

Вся система ИИ и агентов реализована **на чистых Blueprint и встроенных ассетах UE 5.8** в [Content/Pogonya/AI](../Content/Pogonya/AI) (**23 ассета**, **0 изменений в C++**). При старте матча свободные слоты до четырёх участников автоматически заполняются ботами (`bBot = true`), а по периметру двора **«Сектор 04»** движется фоновая толпа из **10 рабочих ночной смены** на базе **Mass AI Crowd**.

---

## 1. AIController, Behavior Tree, Blackboard и Custom Decorator

- **`BP_PogonyaAIController`** (наследует `AAIController`) автоматически подключается к `BP_PogonyaCharacter` (`AutoPossessAI = PlacedInWorldOrSpawned`) и запускает **`BT_Hunter`** (`01_Start_BehaviorTree`) с памятью **`BB_Hunter`** (12 ключей: `SelfActor`, `TargetActor`, `LastKnownLocation`, `MoveLocation`, `PatrolLocation`, `CoverLocation`, `AttackLocation`, `HasLineOfSight`, `InvestigatingNoise`, `GuardPostClaimed`, `PatrolIndex`, `PatrolDirection`).
- **`BTD_IsBotActive`** (`BTDecorator_BlueprintBase`) проверяет, что бот активен (`bBot && bHunter && !bOut && bStarted && !bFinished`).
- **`BTD_CanChaseTarget`** — кастомный Blueprint-декоратор (`PerformConditionCheckAI`), разрешающий преследование только если у гонщика есть палка (`bStick`), цель жива (`!Target.bOut`) и дистанция `<= MaxChaseDistance` (`2400 см`).
- **`BT_Hunter`** — 6 приоритетных веток под корневым `Selector`:
  1. **Подбор палки:** `BTT_FindNearestPickup` → `MoveTo(MoveLocation)` → `GraphInteract`.
  2. **Погоня и атака:** `BTD_CanChaseTarget` → `RunEQS(EQS_FindAttackPos)` → `MoveTo` → `BTT_AttackTarget`.
  3. **Расследование стимула:** `InvestigatingNoise` → `MoveTo(LastKnownLocation)` → `RunEQS(EQS_FindCover)` → `BTT_ClearInvestigation`.
  4. **Патрулирование маршрута:** `BTT_GetNextPatrolPoint` → `MoveTo(PatrolLocation)` → `BTT_NotifyPatrolArrival`.
  5. **Дежурство на посту КПП (Smart Object):** `BTT_UseGuardPost` (`Find → Claim → MoveTo → Watch → Release`).
  6. **Свободный обход NavMesh:** `BTT_FindRandomPoint` → `MoveTo(MoveLocation)` → `Wait(1,5 с)`.

---

## 2. AI Perception: Sight, Hearing, Touch, Prediction и `LastKnownLocation`

Компонент **`AIPerception`** в `BP_PogonyaAIController` (`02_Perception_Sight_Hearing_Touch_Prediction`) настроен на **4 сенсора**:

| Сенсор | Параметры | Источник стимулов |
| --- | --- | --- |
| **Sight** (доминирующий) | `SightRadius = 1800 см`, `LoseSightRadius = 2200 см`, `70°`, `AutoSuccess = 350 см`, `MaxAge = 6 с` | `UAIPerceptionStimuliSourceComponent` на `BP_PogonyaCharacter` |
| **Hearing** | `HearingRange = 1400 см`, `MaxAge = 5 с` | Граф `11_AI_Perception_Noise` (`EmitFootstepNoise` → `ReportNoiseEvent` при беге) |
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
- **Entity Config (`DA_CrowdWorkerConfig`, 10 трейтов):** `MassLODCollector`, `MassSimulationLOD`, `MassAssortedFragments`, `MassCrowdMember`, `MassCrowdVisualization` (`BP_CrowdWorkerVisual` + Puppet `MassAgentFeetLocationSyncTrait`), `MassMovement` (`bIsCodeDrivenMovement = true`, `150–180 см/с`), `MassZoneGraphNavigation`, `MassSteering`, `MassObstacleAvoidance`, `MassSmoothOrientation`, `MassStateTree`.
- **Обход игрока (`DA_PlayerObstacleConfig`):** на `BP_PogonyaCharacter` добавлен `MassAgentComponent` с `MassNavigationObstacleTrait` — рабочие толпы обходят игрока и ботов.
- **Живая проверка (`AI_MassSpawner_CrowdWorkers`):** в симуляции UE 5.8 спавнятся и активно перемещаются **10 из 10 рабочих** (`max Δ = 778,8 см`, `TOTAL RUNTIME VERIFY FAILS: 0`).

![Живая симуляция: 10 рабочих Mass AI идут по полосам ZoneGraph в Секторе 04](Images/ai-mass-crowd.jpg)

---

## 7. ИИ ботов-беглецов (`09_Bot_Decision` и `10_Bot_Steering`)

Пока гонщик управляется `BT_Hunter`, боты-беглецы используют модульные графы в `BP_PogonyaCharacter`:

- **`09_Bot_Decision`** (каждые `0,35 с`): поиск ключа → движение к `ExitLocation` при наличии ключа или открытых воротах → уклонение от гонщика (`< 650 см` → отход на `+700 см`).
- **`10_Bot_Steering`**: **8 сферических трассировок** (`SphereTraceSingle`, радиус `40 см`, длина `200 см`, углы `0°, ±35°, ±70°, ±110°, +160°`) с весовой формулой:

```text
Score = (Hit ? Hit.Time * 0.7 : 1.5) + Dot(Dir, Desired) * 0.5
```

| Дерево решений беглецов (`09_Bot_Decision`) | 8-лучевой обход (`10_Bot_Steering`) |
| --- | --- |
| ![Блок-схема 09_Bot_Decision](Images/bot-decision.jpg) | ![Схема 8 лучей и формула оценки в 10_Bot_Steering](Images/bot-steering.jpg) |

---

## Полный список 23 чистых ИИ-ассетов (`Content/Pogonya/AI`)

| Категория | Ассеты |
| --- | --- |
| **Контроллер, BT, BB, Decorators** | `BP_PogonyaAIController`, `BT_Hunter`, `BB_Hunter`, `BTD_IsBotActive`, `BTD_CanChaseTarget` |
| **Задачи BT (Tasks)** | `BTT_FindNearestPickup`, `BTT_AttackTarget`, `BTT_ClearInvestigation`, `BTT_GetNextPatrolPoint`, `BTT_NotifyPatrolArrival`, `BTT_UseGuardPost`, `BTT_FindRandomPoint` |
| **EQS и навигация** | `EQC_TargetPlayer`, `EQS_FindCover`, `EQS_FindAttackPos`, `BP_PatrolRoute`, `BP_ObstacleZone` |
| **Smart Object** | `SO_GuardPost`, `BP_GuardPost` |
| **Mass AI Crowd и State Tree** | `BP_CrowdWorkerVisual`, `ST_CrowdWorker`, `DA_CrowdWorkerConfig`, `DA_PlayerObstacleConfig` |

[Архитектура UE5](Blueprints.md) · [Графика](Art.md) · [Назад к README](../README.md)
