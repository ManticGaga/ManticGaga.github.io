---
title: "Forest — Лесная станция"
description: "Forest — активная кастомная карта ServerStorage/Stations/Custom/Forest, собранная китом Dev/ForestKit; хозяин — Зомби."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `Forest` — активная кастомная карта `ServerStorage/Stations/Custom/Forest`, собранная китом `Dev/ForestKit`; хозяин — Зомби. Не вариант Base, а отдельная сборка.

**Связи:** [[owners/zombie|Zombie]], [[owners/forest-door|ForestDoor]], [[stations/base|Base]], `ServerStorage/Dev/Docs/MAPS`

## Что известно

- Кастомные карты собраны в `SS/Stations/Custom`: Forest — хозяин Зомби, сборка `Dev/ForestKit` (`ServerStorage/Dev/Docs/MAPS:22-26`).
- Входит в активный заезд: Tutorial2 → Tunnels → Forest → Factory → Spider (`MAPS:32-35`).
- Двери дальней станции Леса реализованы поддерживающей системой `ServerScriptService/Monsters/ForestDoor`: кнопка, отсчёт, закрытие, после которого зомби не пройти (`ForestDoor:2-8`).
- Профиль Forest в `StationAmbience.Profiles` имеет `ClockTime = 0` и `OutsideReverb` (`MAPS:45-47`).

## Что не проверено

- Точные числа дверей/спавна — в `BalanceConfig.Zombie.Door` и `BalanceConfig.Zombie`, здесь не перечислены.