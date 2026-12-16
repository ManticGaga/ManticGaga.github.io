---
title: "PostOffice — Почтамт (выключенный вариант)"
description: "PostOffice — готовый вариант ServerStorage/Stations/Variants/PostOffice с хозяином Обходчиком."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `PostOffice` — готовый вариант `ServerStorage/Stations/Variants/PostOffice` с хозяином Обходчиком. Он **ОТКЛЮЧЁН** в текущем заезде и не должен смешиваться с активным составом.

**Связи:** [[owners/warden|Warden]], [[stations/base|Base]], [[systems/contracts|Contracts]], `ServerStorage/Dev/Docs/MAPS`

## Решение владельца

- Статус «ОТКЛЮЧЁН (готов, до переделки под пересадку)» (`ServerStorage/Dev/Docs/MAPS:19`). Активный состав — только Tunnels, Forest, Factory, Spider (`MAPS:32-35`).
- PostOffice-профиль выключен и в RoomKit showcase: тематический заготовленный комплект, не активировать.

## Что известно

- Хозяин варианта — Обходчик (`MAPS:19`); правила «НЕ ШУМИ» и звуковой слух описаны в `ServerStorage/Dev/Docs/ENEMIES:15-20`.
- Заказы Почтамта (`Parcels`, `Letter`, `BreakBottle`, `FeedWarden`, `LureWarden`, `Box17`, `StealKeys`, `CoopKeys`) перечислены в `Docs/QUESTS:31-42`, но в активном заезде не выдаются, пока вариант выключен.
- Профиль PostOffice есть в `StationAmbience.Profiles` (`MAPS:45-47`) — как заготовка.

## Что не проверено

- Дата и условия повторного включения — не подтверждено.