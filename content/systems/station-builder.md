---
title: "StationBuilder — сборка станции из Base и варианта"
description: "Services/StationBuilder собирает модель станции: Stations/Base + модули варианта в сокеты, палитру, свет и аномалии; при отсутствии варианта используется готовый шаблон."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `Services/StationBuilder` собирает модель станции: `Stations/Base` + модули варианта в сокеты, палитру, свет и аномалии; при отсутствии варианта используется готовый шаблон. Это сервис, не карта.

**Связи:** [[stations/base|Base]], [[stations/modular/factory|Factory]], [[roomkit/showcase|RoomKitShowcase]], `ServerScriptService/Services/StationBuilder`

## Что известно

- Сборка: `SS/Stations/Base` + вариант `SS/Stations/Variants/<Имя>`; нет варианта — клон старого шаблона (`ServerScriptService/Services/StationBuilder:1-3`; `Docs/MAPS:4-5`).
- `Base/Sockets/Socket_<Имя>` — Part с заглушкой по умолчанию; вариант содержит `Modules` с моделями имён сокетов, которые ставятся `PivotTo` в CFrame сокета, и `Extras` в координатах Base (`StationBuilder:2-7,46-67`).
- Атрибуты варианта (`Owner`, `LightColor`, `Brightness`, `Fog`, `Paint_<Ключ>`, `ShopLight_<Ключ>`) копируются на станцию; лампы `StationLight` с `ShopLight_*` выключаются до рубильника (`StationBuilder:4-7,69-90`).
- Аномалии из `BalanceConfig.Metro.Anomalies`; модели `Add` — в `SS/Stations/Anomalies`, выбранные id пишутся в атрибут `Anomalies` (`StationBuilder:8`; `Docs/MAPS:37-40`).
- Публичные точки: `StationBuilder:Build(name)`, `:Label(station,index,name)`, `:AddEntryCorridor(station,name,exit?)`; `:Init`/`:Start` пустые.

## Что не проверено

- Точный список сокетов и полей палитры зависит от конкретной модели варианта; источник — модель и модуль.