---
title: "Архитектура — поток выполнения"
description: "Поток от старта игры до стоянки: Main поднимает сервисы, PlaceMode выбирает лобби или заезд, RunService_ ведёт группу по станциям, TrainTransit и StationBuilder готовят карту."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Поток от старта игры до стоянки: `Main` поднимает сервисы, `PlaceMode` выбирает лобби или заезд, `RunService_` ведёт группу по станциям, `TrainTransit` и `StationBuilder` готовят карту, `StationStateMachine` ведёт таймлайн стоянки. Клиент получает уже собранное состояние; детали описаны со ссылками на исходники.

**Связи:** [[architecture/overview|Overview]], `ServerScriptService/Main`, `Services/RunService_`, `Services/StationStateMachine`, `StarterPlayer/StarterPlayerScripts/ClientMain`

## 1. Старт

- `ServerScriptService/Main` требует модули в порядке `ORDER` и вызывает `:Init` всем, затем `:Start` (`Main:7-46`). В `ORDER` — 22 сервиса и 5 хозяев (Statue, Warden, Shadow, Zombie, Spider); `TeleportHandler` и `StationBuilder` туда не входят, но требуются другими модулями (`Main:7-35`).
- В Studio `Main` создаёт `ServerStorage.DevHook` для вызова методов сервисов из плейтеста (`Main:48-61`).
- Клиент: `ClientMain` требует `Controllers` по списку `ORDER`, затем `:Init`/`:Start` (`ClientMain:2-15`).

## 2. Режим игры

- `PlaceMode.get` возвращает `"Run"` для закрытого сервера (`PrivateServerId` есть, владельца нет), иначе `"Lobby"`; в Studio режим берётся из `BalanceConfig.Debug.StudioMode` (`Shared/PlaceMode:1-16`).
- Стартовые значения: `Debug.StudioMode = "Lobby"`, `AutoStart = true`, `StartDelay = 10`, `RestartDelay = 15` (`Shared/BalanceConfig:4-16`). Точные сценарии старта вне Studio здесь не разбирались.

## 3. Заезд

- `RunService_`: сначала обучение, затем станции `Metro.Variants` по разу, переезды, финал в депо и перезапуск; после стоянки — голосование «В депо / Дальше» (`Services/RunService_:1-6`).
- Порядок станций: `Debug.OrderOverride`, иначе `Metro.FixedOrder` или случайная перестановка (`RunService_:138-144`).
- `runOnce` обновляет персонажей, сбрасывает `EconomyService`, `ContractService`, `StationStateMachine`, учитывает билет «Последний рейс» и решение об обучении (`RunService_:175-209`).

## 4. Подготовка станции

- `TrainTransit:LoadStation(name)` загружает модель станции; вызов из переезда — в `TrainTransit:Travel` (`Services/TrainTransit:232,284`). Поезд физически не движется: клиент рисует ход по событиям `TransitFx` (`TrainTransit:1-4`).
- `StationBuilder` собирает `Stations/Base` + вариант из `Stations/Variants`, заполняет сокеты `Socket_*`, применяет палитру/свет и аномалии (`Services/StationBuilder:1-8,46-90`).
- `StationStateMachine:Run(index, name, lastRun)` берёт активную станцию у `TrainTransit:GetActiveStation` и выставляет атрибуты `RunState`: `Phase`, `Station`, `StationName`, `InsideOut`, `DepartureAvailable`, `CountdownEnd` и другие (`Services/StationStateMachine:179-207`).
- Хозяин выбирается по атрибуту `Owner` варианта: `Statue→Factory`, `Warden→PostOffice`, `Shadow→Tunnels`, `Zombie→Forest`, `Spider→Spider`; имя станции — запасной ключ (`StationStateMachine:35-49,221`).
- Вызовы `SetupStation` для Interaction/Economy/Item/Traverse/Contract, `StationBuilder:Label` и `owner:Spawn` обёрнуты в `safe`/`pcall`: ошибка такой логики не должна блокировать отправление (`StationStateMachine:136-138,215-222`).

## 5. Таймлайн стоянки

- Кнопка «Отправление» запускает отсчёт; телефонное действие `PhoneAction = "Extend"` продлевает его за деньги один раз (`StationStateMachine:2,81-112`).
- В конце отсчёта работает «магнит дверей»: игрок у незапертой двери с тегом `WagonDoor` втягивается в вагон (`StationStateMachine:114-134`).
- Турникет открывается по `BalanceConfig.PerStation.Turnstile[index]` (`StationStateMachine:223-224`); деньги и статус игрока обрабатывает `EconomyService` (`Services/EconomyService:1-2,32-61`).
- Заказы открываются через `ContractService:StationOpen(index, name)` (`StationStateMachine:219`; `Services/ContractService:1-4`).

## 6. Состояние и данные

- `DataService` хранит профиль в DataStore (`wallet`, `bank`, `flags`, `upgrades`, `loadout`, `stars`, `bestExit`, `reachedEnd`, `ticket`, `audio`), публикует атрибуты игрока и ведёт лидерборды через OrderedDataStore (`Services/DataService:2-3,15-26,64-80`).
- `Remotes` создаёт `RemoteEvents`, даёт доступ через `get(name)` и проверяет rate limit через `allow(player, name)` (`Shared/Remotes:8-52,70-90`).
- `Strings` содержит `ru`/`en`/`es` и `WORLD_EN`/`WORLD_ES`; новый ключ добавляется сразу во все языки (`Shared/Strings:1-4`).
- `RoomKit` showcase не входит в этот поток: он изолирован, к `RunService`/`Metro.Variants` не подключён.

## Не подтверждено

- Полный граф вызовов между всеми 22 сервисами: читались только точки входа и перечисленные модули.
- Поведение `TeleportHandler`, `LobbyService`, `TutorialService`, `IntroService`, `ForestDoor` и клиентских контроллеров в этом потоке — отдельные исходники не разбирались.
- Числа таймлайна сверх указанных строк — брать из `BalanceConfig`, а не из этой страницы.