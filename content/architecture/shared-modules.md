---
title: "Архитектура — общие модули ReplicatedStorage/Shared"
description: "Каталог шести ModuleScript в ReplicatedStorage/Shared: конфиг, типы, remotes, строки, режим игры и поверхности."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Каталог шести ModuleScript в `ReplicatedStorage/Shared`: конфиг, типы, remotes, строки, режим игры и поверхности. Все числа игры живут в `BalanceConfig`; клиент и сервер читают одни и те же общие модули.

**Связи:** [[architecture/overview|Overview]], [[architecture/runtime-flow|RuntimeFlow]], [[architecture/client-controllers|ClientControllers]], `ReplicatedStorage/Shared`

## Статусы

- `active` — модуль прямо требуется серверными/клиентскими модулями, подтверждено точечным чтением Source.
- `unknown` — использование не подтверждено.

## Каталог

| Roblox path | Ответственность и границы (по Source) | Wiki links | Статус |
|---|---|---|---|
| `ReplicatedStorage/Shared/BalanceConfig` | Единственное место всех чисел игры; `Debug`, `Run`, `Metro`, `Player`, `Items`, `Bank`, `Contracts`, `RoomKit` (`BalanceConfig:1-16,1597-1686`) | [[architecture/overview\|Overview]], [[roomkit/showcase\|RoomKitShowcase]] | active |
| `ReplicatedStorage/Shared/Types` | Пустой модуль: `local Types = {}` / `return Types`; `--!strict` (`Types:1-4`). Требование в коде не найдено | [[architecture/overview\|Overview]] | unknown — нет `require`, нет полей |
| `ReplicatedStorage/Shared/Remotes` | Создаёт `RemoteEvents` с фиксированным списком имён, `get(name)` и `allow(player,name)` — rate limit (`Remotes:8-52,70-90`) | [[architecture/server-services\|ServerServices]] | active |
| `ReplicatedStorage/Shared/Strings` | Словари `ru`/`en`/`es` и `WORLD_EN`/`WORLD_ES`; правило: новый ключ сразу во все языки (`Strings:1-4`) | [[architecture/client-controllers\|ClientControllers]], [[roomkit/showcase\|RoomKitShowcase]] | active |
| `ReplicatedStorage/Shared/PlaceMode` | `get` → `"Run"` для закрытого сервера, иначе `"Lobby"`; в Studio — `BalanceConfig.Debug.StudioMode` (`PlaceMode:1-16`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `ReplicatedStorage/Shared/Surfaces` | Поверхность под ногами для шагов и слуха Обходчика; атрибут `Surface` сильнее материала (`Surfaces:1-3,12-20`) | [[architecture/client-controllers\|ClientControllers]], [[owners/warden\|Warden]] | active |

## Что не проверено и границы

- Точные значения всех ключей `BalanceConfig` здесь не дублируются: источник — сам модуль и Docs-страницы сущностей.
- `Types` помечен unknown: найдено только упоминание в проектной документации, а не `require` в прочитанных сервисах/контроллерах; возможны непрочитанные потребители — не подтверждено.
- Запрет числовых литералов вне конфига — правило; фактическое соблюдение во всех модулях не аудировалось.