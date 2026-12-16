---
title: "MonsterUtil — поддерживающая система хозяев"
description: "MonsterUtil — общий модуль для всех хозяев: движение по PathfindingService, поиск игроков, сборка тела-плейсхолдера."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `MonsterUtil` — общий модуль для всех хозяев: движение по `PathfindingService`, поиск игроков, сборка тела-плейсхолдера. Это не самостоятельный хозяин и не сущность станции.

**Связи:** [[guides/statue|Statue]], [[owners/warden|Warden]], [[owners/zombie|Zombie]], `ServerScriptService/Monsters/MonsterUtil`

## Что известно

- Общее для хозяев: движение по пути (`PathfindingService`), поиск игроков, сборка тела-плейсхолдера (`ServerScriptService/Monsters/MonsterUtil:1-4`).
- Сквозь стены не ходит: цель видна через spherecast — идёт прямо; иначе по пути; если пути нет — ищет точку рядом с целью (`MonsterUtil:2-4`).
- `newMover(root)` создаёт состояние `Mover` с полями `root`, `height`, `target`, `waypoints`, `index`, `computing`, `lastCompute`, `speed`, `stuck` (`MonsterUtil:13-23,27-39`).
- `Docs/ENEMIES` фиксирует общее правило: касание = смерть при `Monsters.KillDistance = 3.5`, `KillHeight = 4`; патфайндинг через MonsterUtil (`ServerStorage/Dev/Docs/ENEMIES:4-5`).

## Что не проверено

- Остальные функции модуля (свет, спавн, rootOf) не разбирались в этой странице; сверять с исходником.