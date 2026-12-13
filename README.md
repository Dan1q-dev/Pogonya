# Погоня — Сектор 04

![Unreal Engine 5.8](https://img.shields.io/badge/Unreal%20Engine-5.8-0E1128?style=flat-square&logo=unrealengine&logoColor=white)
![Blueprints / C++](https://img.shields.io/badge/Logic-Blueprints%20%2F%20C%2B%2B-FF9A3C?style=flat-square)
![Blender 5.3](https://img.shields.io/badge/3D%20Assets-Blender-5CA9FF?style=flat-square&logo=blender&logoColor=white)
![Autotests 31/31 PASS](https://img.shields.io/badge/Autotests-31%2F31%20PASS-4CE0C3?style=flat-square)
![Genre Collect & Escape](https://img.shields.io/badge/Genre-Collect%20%26%20Escape-F05D4E?style=flat-square)

**Нуркатова Альбина и Торегали Ерасыл**  
Совместный сквозной проект в жанре **Collect & Escape** на **Unreal Engine 5.8**. Локация — ночной промышленный двор **«Сектор 04»**.

![Гонщик, беглец, ключ и ворота выхода в ночном дворе «Сектор 04»](Docs/Images/characters-ingame.jpg)

Один случайный участник становится **гонщиком**, остальные — **беглецами** (до четырёх участников состав автоматически дополняется ботами). Беглецы ищут общий **ключ**, открывают **ворота** и выбираются с территории. Гонщик ищет **палку** и останавливает беглецов ударами: третье попадание выводит беглеца из раунда, а его ключ выпадает рядом. Раунд длится **6 минут**: если хотя бы один беглец успел спастись, побеждают беглецы, иначе побеждает гонщик.

---

## Галерея игры

| Главное меню (Slate C++) | HUD беглеца | Гонщик с палкой |
| --- | --- | --- |
| ![Главное меню: Играть, Управление, Выход](Docs/Images/main-menu.jpg) | ![HUD беглеца: роль, задача, 2/3 жизней, таймер](Docs/Images/runner-hud.jpg) | ![HUD гонщика и преследование беглецов](Docs/Images/hunter-hud.jpg) |

| Открытые ворота выхода | Smart Object КПП и NavMesh | Mass AI Crowd (10 рабочих) |
| --- | --- | --- |
| ![Ворота открыты ключом — путь к спасению](Docs/Images/gate-open.jpg) | ![Пост охраны Smart Object BP_GuardPost у КПП CONTROL](Docs/Images/ai-guardpost-smartobject.jpg) | ![10 рабочих Mass AI идут по полосам ZoneGraph в Секторе 04](Docs/Images/ai-mass-crowd.jpg) |

| Панорама «Сектор 04» | Модели в Blender | Dynamic NavMesh и ZoneGraph |
| --- | --- | --- |
| ![Ночной промышленный двор, контейнеры и освещение](Docs/Images/sector-overview.jpg) | ![Исходные low-poly ассеты окружения и материалов](Docs/Images/blender-environment.jpg) | ![Сектор 04: Dynamic RecastNavMesh, BP_ObstacleZone и ZoneGraph](Docs/Images/ai-navmesh-zonegraph.jpg) |

[Смотреть видео «Погоня — Сектор 04» с подсказками (1:43)](Docs/Media/Pogonya-captioned.mp4)

![Предпросмотр раунда: меню, беглец, подсказка ключа, гонщик, открытые ворота и панорама двора](Docs/Images/game-preview.gif)

*Все скриншоты и GIF сняты напрямую из игрового билда без интерфейса редактора и курсора.*

---

## Три направления сквозного проекта

| Направление | Что реализовано | Документация |
| --- | --- | --- |
| **Архитектура UE5 и Blueprints/C++** | 7 чистых игровых Blueprint-классов, 12 модульных графов в `BP_PogonyaCharacter`, Vector-движение створок ворот (`FInterpTo`) и предметов, процедурная анимация, 3 жизни, Slate-меню, HUD, Listen Server, **31/31 автотестов PASS**. | [Docs/Blueprints.md](Docs/Blueprints.md) |
| **Разработка игр и 2D/3D-графика** | 12 редактируемых low-poly ассетов в `Blender/` (персонажи ≈ 630 пол., окружение 1 296 пол.), каркас персонажа и UV `Hunter_Hood` (288 пол.), 17 PBR-материалов, ночной свет и Python-сборка сцены (`build_sector.py`, `build_blender_assets.py`). | [Docs/Art.md](Docs/Art.md) |
| **ИИ для игр: агенты и решения** | **27 чистых Blueprint/UE5 ИИ-ассетов** (0 строк игрового C++): `BP_PogonyaAIController`, `BT_Hunter` (ветки Гонщика и Беглецов на Dynamic NavMesh), `BB_Hunter`, 3 декоратора (`BTD_IsBotActive`, `BTD_IsHunter`, `BTD_CanChaseTarget`), 2 сервиса (`BTS_HunterCombat`, `BTS_RunnerBrain`), 8 задач, 4-сенсорный `AIPerception` (`Sight`/`Hearing`/`Touch`/`Prediction`), `BP_PatrolRoute` (`Loop`/`Return`), Dynamic `RecastNavMesh` + `NavArea_Obstacle`, `EQS_FindCover` & `EQS_FindAttackPos`, Smart Object `SO_GuardPost`, **Mass AI Crowd** (`ZoneGraph` 4 полосы + `ST_CrowdWorker` + 10 анимированных рабочих с коллизией). | [Docs/AI.md](Docs/AI.md) |

Идея, роли и правила победы описаны в [Docs/Concept.md](Docs/Concept.md), итоговая презентация (21 слайд) — в [Presentations/Pogonya_Rubezhka_2026.pptx](Presentations/Pogonya_Rubezhka_2026.pptx), а пошаговый навигатор по графам для защиты — в [КАК_ОТКРЫТЬ_ГРАФЫ.txt](КАК_ОТКРЫТЬ_ГРАФЫ.txt).

---

## Структура репозитория

```text
Pogonya/
├── Content/Pogonya/
│   ├── AI/                  # 27 чистых Blueprint/UE5 ИИ-ассетов (BT, BB, Services, Perception, EQS, Patrol, SmartObject, Mass AI, StateTree)
│   ├── Blueprints/          # 7 игровых Blueprint (Character, GameMode, GameState, HUD, Pickup, Gate, Controller)
│   ├── Maps/                # Основная карта L_Sector04.umap
│   ├── Materials/           # 17 PBR-материалов окружения и ролей
│   └── Textures/            # Текстура кирпича T_Brick
├── Source/
│   ├── Pogonya/             # Slate-меню (PogonyaGameViewportClient) и тестовый раннер (BlueprintTestHarness)
│   └── PogonyaGraphEditor/  # Редакторский генератор Blueprint-графов
├── Blender/                 # Исходники Pogonya_Characters.blend и Pogonya_Environment.blend
├── Scripts/                 # Python-пайплайн (build_sector.py, build_blender_assets.py) и скрипты запуска
├── Docs/                    # Документация по трём дисциплинам + чистые скриншоты и блок-схемы
├── Presentations/           # Итоговая презентация Pogonya_Rubezhka_2026.pptx (21 слайд)
├── Play.cmd / Host.cmd      # Быстрый запуск одиночного матча и LAN-сервера
├── OpenBlueprints.cmd       # Быстрое открытие ключевых графов к защите
└── Pogonya.uproject         # Конфигурация проекта Unreal Engine 5.8
```

Служебные папки (`Binaries/`, `DerivedDataCache/`, `Intermediate/`, `Saved/`, `Reports/`) исключены через [.gitignore](.gitignore).

---

## Запуск на Windows и автотесты

1. Установите **Unreal Engine 5.8** и **Visual Studio 2022 / Build Tools** с инструментами C++ и Windows SDK.
2. Клонируйте репозиторий в путь без кириллицы, например `C:\Projects\Pogonya`.
3. Откройте [Pogonya.uproject](Pogonya.uproject) (при запросе подтвердите сборку модулей) или запустите одиночную игру через [Play.cmd](Play.cmd) *(скрипт по умолчанию ищет движок в `C:\Program Files\Epic Games\UE_5.8`)*.
4. Нажмите **«Играть»** и дождитесь окончания 8-секундной подготовки.

Сборка модулей редактора вручную:

```powershell
$project = (Resolve-Path '.\Pogonya.uproject').Path
& 'C:\Program Files\Epic Games\UE_5.8\Engine\Build\BatchFiles\Build.bat' PogonyaEditor Win64 Development "-Project=$project" -WaitMutex
```

Запуск встроенного набора из **31 автотеста Blueprint** (`Failures: 0`, отчёт сохраняется в `Saved/PureBlueprintSelfTest.txt`):

```powershell
& 'C:\Program Files\Epic Games\UE_5.8\Engine\Binaries\Win64\UnrealEditor.exe' "$project" /Game/Pogonya/Maps/L_Sector04 -game -windowed -ResX=1280 -ResY=720 -PogonyaBlueprintSelfTest -nosound
```

Параметры сетевого LAN-запуска (`Host.cmd` и `Launch.ps1 -Join <IP>`) описаны в [README_RU.md](README_RU.md#несколько-игроков).

---

## Управление

| Клавиша | Назначение |
| --- | --- |
| `W` `A` `S` `D` | Движение |
| `Мышь` | Обзор |
| `Shift` | Бег |
| `Пробел` | Прыжок |
| `E` | Подобрать ключ / палку, открыть ворота или выйти |
| `ЛКМ` | Удар палкой (для гонщика, когда палка подобрана) |
| `R` | Перезапустить раунд |

---

## Авторы и использование ресурсов

Проект выполняли совместно **Нуркатова Альбина** и **Торегали Ерасыл**. Историю добавления стартового меню, исправления сборки и документации можно проследить по Pull Requests ([#1](https://github.com/erasyltregali-art/Pogonya/pull/1), [#2](https://github.com/erasyltregali-art/Pogonya/pull/2), [#3](https://github.com/erasyltregali-art/Pogonya/pull/3)).

- Собственные 3D-модели и материалы находятся в [Blender/](Blender) и [Content/Pogonya/](Content/Pogonya).
- Стартовые ассеты `Mannequins` и `ThirdPerson` принадлежат Epic Games ([Unreal Engine EULA](https://www.unrealengine.com/eula/unreal)) и на действующей карте `L_Sector04` не заменяют модели персонажей проекта.
- ИИ-инструменты использовались вспомогательно при оформлении меню, документации и презентации; все Blueprint-графы, параметры и скрипты доступны для разбора на защите.

## Сравнение со Stack O Bot

Обе игры используют вид от третьего лица и интерактивные объекты для открытия выхода из уровня. В [Stack O Bot](https://dev.epicgames.com/documentation/en-us/unreal-engine/stack-o-bot-sample-game-in-unreal-engine) игрок решает платформенные и физические задачи, чтобы активировать портал. В «Погоне» беглецы ищут общий ключ и открывают раздвижные ворота, одновременно избегая преследования гонщика.
