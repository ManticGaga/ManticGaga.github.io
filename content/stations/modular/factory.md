---
title: "Factory — Заводская станция (активный вариант)"
description: "Factory — активный вариант ServerStorage/Stations/Variants/Factory; хозяин — Статуя."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `Factory` — активный вариант `ServerStorage/Stations/Variants/Factory`; хозяин — Статуя. Входит в фиксированный заезд после Tutorial2 → Tunnels → Forest.

**Связи:** [[guides/statue|Statue]], [[stations/base|Base]], [[systems/contracts|Contracts]], `ServerStorage/Dev/Docs/MAPS`

## Что известно

- Вариант Factory (Заводская), хозяин Статуя, статус «в заезде» (`ServerStorage/Dev/Docs/MAPS:14-18`).
- Активный состав: `BalanceConfig.Metro.Variants = { "Tunnels", "Forest", "Factory", "Spider" }`, `FixedOrder = true`; порядок Tutorial2 → Tunnels → Forest → Factory → голосование → Spider (`MAPS:32-35`).
- Хозяин варианта задаётся атрибутом Owner в `StationBuilder`; `StationStateMachine` выбирает Statue по `OWNER_BY_ATTR` (`ServerScriptService/Services/StationStateMachine:35-49,221`).
- Свой профиль атмосферы в `StationAmbience.Profiles` (Ambient/Fog/LampColor/Reverb/Sound/Flicker) (`MAPS:45-48`).

## Что не проверено

- Конкретные значения профиля Factory не выписаны; брать из `StarterPlayer/StarterPlayerScripts/Controllers/StationAmbience` и BalanceConfig.