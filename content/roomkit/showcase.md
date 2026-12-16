---
title: "RoomKit showcase — изолированная витрина (не активная игра)"
description: "Изолированный Workspace/NightShiftTest/RoomKitShowroom с 10 комнатами и 5 темами."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Изолированный `Workspace/NightShiftTest/RoomKitShowroom` с 10 комнатами и 5 темами. Это blockout-витрина RoomKit: не подключена к `RunService`/`Metro.Variants`, владелец не выбран (`RK011`), визуал не является финальным артом. Текущая облачная версия — **v121**.

**Связи:** [[systems/station-builder|StationBuilder]], PostOffice, [[architecture/runtime-flow|RuntimeFlow]]

## Что известно

- Витрина: `Workspace/NightShiftTest/RoomKitShowroom`; дескриптор `seed=42`, `stationKey="showcase"`, `mode="Standalone"`, 10 узлов / 11 рёбер, `validation.ok=true`, `fatal=[]`, `dropped=[]`, `degraded=false`, `codes=["RK011"]`.
| Конфиг игры | `BalanceConfig.RoomKit` — `Schema=1`, `CellStuds=4`, `CorridorMax=3`, `CorridorMaxLong=40`, `MaxOwners=1`, `RouteOwner="TBD"`, `OwnerSpawnRoomKey="service_corridor"` |
- Маркеры витрины: 27 `StationLight` с дочерним `PointLight`, 1 `OwnerSpawn` (`NK_n3_service_corridor`), 1 `Turnstile` (`NK_n7_emergency_exit`), 0 скриптов в ките и витрине.
- Локализация легенды: 66 подписей, 20 ключей `RoomKit_*` в ru/en/es, в Play (Client) `66/66` resolved, `unresolved_keys=0`.
- Визуальная приёмка по кадрам **не пройдена**: два снимка вернули `Request timed out`; читаемость борда и комнаты не подтверждена.
- Видео `wob-90996000071.mp4`: 30.028 с, 1440×784, 785 кадров, 727 drops — **не плавный непрерывный walkthrough**.

## Версии витрины

- **Текущая облачная версия: v121** — подтверждено после повторной сверки. Витрина по-прежнему изолированный blockout, не активная игра.
- Подтверждённые снимки: **v118** — первое сохранение витрины; **v119** — сохранение легенды; **v121** — сохранение после зеркальной сверки.
- **v120 не подтверждено**: версия не утверждается, данных в доступных источниках нет.
- Publish: доступные источники фиксируют только cloud save; о Publish данных нет — **не подтверждено**.
- **Заменяет прежний статус:** прежний конфликт v118/v119 снят; эта страница заменяет статус раннего черновика.
- Владелец не выбран (`RK011`): это витрина, не активная игра; `PostOffice` в витрине не активирован.
- Финальный арт не утверждён; блокout — не релизный контент.

## Границы

- Эта страница ничего не сохраняет и не меняет в игре: витрина изолирована от `RunService`/`Metro.Variants` и Base.