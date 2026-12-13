# Архитектура Unreal Engine 5 и Blueprints

Карта [L_Sector04](../Content/Pogonya/Maps/L_Sector04.umap) работает на чистых игровых Blueprint-классах в [Content/Pogonya/Blueprints](../Content/Pogonya/Blueprints) без вызовов игрового C++ (подтверждено автотестами). В редакторе откройте **Content Drawer → Pogonya → Blueprints → My Blueprint → Graphs** или запустите `OpenBlueprints.cmd`.

## Схема связей семи классов

```mermaid
flowchart LR
    Controller["BP_PogonyaController"] -->|ServerRestartRound [R]| Mode["BP_PogonyaGameMode"]
    Mode -->|Роли, Lives = 3, тайники| Character["BP_PogonyaCharacter"]
    Mode -->|Таймер 360 с и итог| State["BP_PogonyaGameState"]
    Character -->|GraphInteract [E]| Pickup["BP_PogonyaPickup"]
    Character -->|Ключ открывает выход| State
    State -->|bGateOpen → FInterpTo| Gate["BP_PogonyaGate"]
    Character -->|Роль и Lives| HUD["BP_PogonyaHUD"]
    State -->|Время и Escaped| HUD
```

В `BP_PogonyaCharacter` логика разделена на **12 именованных графов**: `00_Input_and_Network`, `01_Movement`, `02_Camera_and_Sprint`, `03_Pickups_and_Escape`, `04_Stick_Attack`, `05_Three_Lives_and_Death`, `06_Jump`, `07_Appearance`, `08_Tick_and_Animation`, `09_Bot_Decision`, `10_Bot_Steering`, `11_AI_Perception_Noise`. Подсистема ИИ гонщика, патрулирования, EQS, Smart Object и Mass AI Crowd вынесена в **23 чистых Blueprint/UE5-ассета** в [Content/Pogonya/AI](../Content/Pogonya/AI) (подробнее в [Docs/AI.md](AI.md)).

## Предметы, ворота и побег (`03_Pickups_and_Escape`)

`BP_PogonyaPickup` использует флаг `bKey` (ключ или палка) и вращается на `32°/с` через `AddActorLocalRotation`. По нажатию `E` серверное событие `GraphInteract` перебирает предметы в радиусе `PickupRange` (`190 см`), проверяет роль (`bKey != bHunter`), затем у ворот выставляет `bGateOpen = true` и засчитывает побег (`bEscaped`, `Escaped + 1`). `BP_PogonyaGate` сдвигает створки на `±620 см` через `FInterpTo(OpenAmount, Target, DeltaSeconds, 2.2)`.

![Блок-схема GraphInteract: подбор предметов, открытие ворот и побег](Images/pickups-and-escape.jpg)

## Удар палкой и три жизни (`04_Stick_Attack`, `05_Three_Lives_and_Death`)

`StartRound` задаёт `Lives = 3`. `GraphAttack` проверяет роль и палку, задержку `AttackCooldown = 0,8 с`, дистанцию `AttackRange = 180 см`, сектор впереди (`Dot ≥ 0,25`) и отсутствие стены через `LineTraceSingle`. Подтверждённое попадание вызывает `GraphReceiveHit`: проверяется неуязвимость `HitInvulnerability = 1,2 с`, списывается 1 жизнь, при `Lives ≤ 0` игрок выбывает (`bOut = true`), а ключ при наличии спавнится рядом.

![Блок-схемы GraphAttack и GraphReceiveHit](Images/lives-graph.jpg)

## HUD, стартовое меню и автотесты

- **`BP_PogonyaHUD`** рисует роль («ВЫ — ГОНЩИК» / «ВЫ — БЕГЛЕЦ»), текущую цель, три полоски жизней, таймер, число спасшихся, подсказки `[E]` и экран результата.
- **Стартовое меню** собрано на Slate C++ в [PogonyaGameViewportClient.cpp](../Source/Pogonya/PogonyaGameViewportClient.cpp): ставит игру на паузу, переводит ввод в `FInputModeUIOnly`, позволяет перейти во вкладку «Управление» или начать игру.
- **Процедурная анимация (`08_Tick_and_Animation`)**: анимирует движение рук, ног и взмах палки сегментной модели в реальном времени.
- **Автотесты (`-PogonyaBlueprintSelfTest`)**: пройдено **31 из 31** проверок (`Failures: 0`), включая чистую иерархию Blueprint, бой, блокировку стенами, выпадение ключа, плавное открытие/закрытие ворот и сброс состояния раунда.

| Стартовое меню | HUD в раунде | Открытые ворота |
| --- | --- | --- |
| ![Главное меню без курсора](Images/main-menu.jpg) | ![Интерфейс беглеца и 2/3 жизней](Images/runner-hud.jpg) | ![Ворота открыты ключом](Images/gate-open.jpg) |

[Графика](Art.md) · [ИИ ботов](AI.md) · [Назад к README](../README.md)
