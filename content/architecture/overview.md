---
title: "Архитектура — обзор"
description: "«100K TO LEAVE» — кооп-хоррор в Roblox."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** «100K TO LEAVE» — кооп-хоррор в Roblox. Архитектура делится на сервер (`ServerScriptService/Main` → `Services` → `Monsters`), клиент (`ClientMain` → `Controllers`) и общие модули `ReplicatedStorage/Shared`; решения принимает сервер. Страница фиксирует только проверенные по коду и документации сведения; непроверенное оговорено отдельно.

**Связи:** INDEX, [[architecture/runtime-flow|RuntimeFlow]], `ServerScriptService/Main`, `ReplicatedStorage/Shared/BalanceConfig`

## Слои и точки входа

| Слой | Путь | Подтверждённое назначение |
| --- | --- | --- |
| Серверный бутстрап | `ServerScriptService/Main` (Script) | Требует модули по `ORDER`, вызывает `:Init` всем, затем `:Start`; в Studio создаёт `ServerStorage.DevHook` |
| Сервисы | `ServerScriptService/Services` | 22 ModuleScript в `ORDER`; назначение подтверждено только у прочитанных модулей |
| Хозяева | `ServerScriptService/Monsters` | Statue, Warden, Shadow, Zombie, Spider в `ORDER`; рядом ForestDoor и MonsterUtil |
| Клиент | `StarterPlayer/StarterPlayerScripts/ClientMain` (LocalScript) | Загружает `Controllers` по `ORDER`, вызывает `:Init`/`:Start` |
| Общие модули | `ReplicatedStorage/Shared` | BalanceConfig, Types, Remotes, Strings, PlaceMode, Surfaces |

## Правила, зафиксированные в коде

- `--!strict`; сервисы — ModuleScript с `:Init`/`:Start`; без `_G`.
- Сервер решает деньги, смерть, заказы, проверку Диктора и взгляд Статуи; клиент только сообщает.
- Каждый RemoteEvent проверяет типы, дистанцию и rate limit.
- Все числа игры — в `ReplicatedStorage/Shared/BalanceConfig`.
- Видимые тексты — только через `Shared/Strings`, ключ сразу в `ru`, `en`, `es`; вшитые надписи — в `WORLD_EN`/`WORLD_ES`.
- Тест серверной логики — Local Server с 2 игроками.

## Подтверждённые роли модулей

| Модуль | Роль |
| --- | --- |
| `RunService_` | Заезд: обучение, станции `Metro.Variants`, переезды, финал/депо, голосование |
| `StationStateMachine` | Таймлайн стоянки: отправление, отсчёт, +15 с, хозяин, турникет |
| `TrainTransit` | Вагон, загрузка станций, затемнение/тряска/телепорт; клиент рисует ход через `TransitFx` |
| `ContractService` | Пулы заказов по станциям, карточки, выполнение через сигналы |
| `EconomyService` | Деньги заезда, статус Alive/Dead/Exited, смерть, ящики, турникет |
| `DataService` | Профиль в DataStore (wallet/bank/flags/upgrades/loadout/stars/…) и лидерборды |
| `StationBuilder` | Base + вариант, сокеты `Socket_*`, палитра, аномалии |
| `MonsterUtil` | Общее для хозяев: Pathfinding, поиск игроков, сборка тела |
| `Remotes` | Создание/доступ RemoteEvent, `allow` — rate limit |
| `PlaceMode` | `"Lobby"` / `"Run"`; в Studio — `BalanceConfig.Debug.StudioMode` |

## Границы

- `RoomKit` showcase изолирован: не подключён к `RunService`/`Metro.Variants`, это не активная игра.
- Наличие модуля в папке подтверждается деревом; назначение модулей, не перечисленных в таблице выше, не подтверждено (исходники не читались).

## Не подтверждено

- Роли `TeleportHandler`, `CharacterService`, `ZoneService`, `InteractionService`, `ItemService`, `LeaderboardService`, `ShopService`, `SfxService`, `LobbyService`, `TutorialService`, `WeaponService`, `HealthService`, `BankService`, `IntroService`, `Announcer`, `PingService`, `TraverseService` и `ForestDoor`: в этой странице использованы только имена и место в дереве.
- Любые числа сверх прочитанных строк — сверять с `BalanceConfig` и исходниками модулей.