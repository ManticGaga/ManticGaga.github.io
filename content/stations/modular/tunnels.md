---
title: "Tunnels — Тоннельная станция (активный вариант)"
description: "Tunnels — активный вариант ServerStorage/Stations/Variants/Tunnels; хозяин — Тень."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `Tunnels` — активный вариант `ServerStorage/Stations/Variants/Tunnels`; хозяин — Тень. Первая основная станция заезда после Tutorial2.

**Связи:** [[guides/shadow|Shadow]], [[stations/base|Base]], [[systems/contracts|Contracts]], `ServerStorage/Dev/Docs/MAPS`

## Что известно

- Вариант Tunnels (Тоннельная), хозяин Тень, статус «в заезде» (`ServerStorage/Dev/Docs/MAPS:14-18`).
- Порядок заезда: Tutorial2 → Tunnels → Forest → Factory → голосование → Spider (`MAPS:32-35`).
- `StationStateMachine` сопоставляет Owner Tunnels → Shadow через атрибут варианта (`ServerScriptService/Services/StationStateMachine:35-49,221`).
- Профиль Tunnels есть в `StationAmbience.Profiles`; свет — только тег `StationLight`, `ShopLight` выключен до рубильника (`MAPS:45-48`).

## Что не проверено

- Детали геометрии и точные параметры профиля не приведены; источники — модель варианта и `StationAmbience`.