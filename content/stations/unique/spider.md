---
title: "Spider — станция «Паутина»"
description: "Spider — активная кастомная карта ServerStorage/Stations/Custom/Spider через Dev/SpiderKit; хозяин — Паук."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `Spider` — активная кастомная карта `ServerStorage/Stations/Custom/Spider` через `Dev/SpiderKit`; хозяин — Паук. В заезде идёт последней после голосования на 4-й остановке.

**Связи:** [[owners/spider|Spider]], [[stations/base|Base]], [[items/index|Items]], `ServerStorage/Dev/Docs/MAPS`

## Что известно

- Кастомная карта Spider («Паутина»), хозяин Паук, сборка `Dev/SpiderKit` (`ServerStorage/Dev/Docs/MAPS:22-26`).
- Активный заезд: после Factory идёт голосование, затем Spider (`MAPS:32-35`).
- Хозяин сопоставляется как `Spider→Spider` по атрибуту Owner варианта (`ServerScriptService/Services/StationStateMachine:35-49,221`).
- Контр хозяина: ножницы, огонь, вспышка, рычаг `SpiderSwitch`, открывающий поезд (`ServerStorage/Dev/Docs/ENEMIES:35-41`).
- Профиль Spider есть в `StationAmbience.Profiles` (`MAPS:45-47`).

## Что не проверено

- Полная планировка карты не описана; источник — модель `Stations/Custom/Spider`.