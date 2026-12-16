---
title: "Base — базовая станция метро"
description: "ServerStorage/Stations/Base — одна проработанная карта японского метро без этажей; к ней через сокеты подключаются варианты."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `ServerStorage/Stations/Base` — одна проработанная карта японского метро без этажей; к ней через сокеты подключаются варианты. Это общая основа для Factory/Tunnels/PostOffice/Intro, а не отдельный хозяин.

**Связи:** [[stations/modular/factory|Factory]], [[stations/modular/tunnels|Tunnels]], [[systems/station-builder|StationBuilder]], `ServerStorage/Dev/Docs/MAPS`

## Что известно

- Островная платформа, вестибюль с турникетами, задний зал, лестница к закрытому выходу; без этажей (`ServerStorage/Dev/Docs/MAPS:7-9`).
- Пять сокетов под варианты: `TunnelA`, `TunnelB`, `Exit`, `ServiceDoor`, `Passage`; по умолчанию стоят заглушки (`MAPS:9-10`).
- Теги базы: `Zone`, `CrateSpot` (14), `Locker` (2), `Pickup`, `ActionPoint`, `PhotoTarget`, `Waypoint` (6), `OwnerSpawn`, `Turnstile`, `StationLight` (6), `StationSign` (`MAPS:11-12`).
- Вариант подставляет модули в сокеты; `Extras` лежат в координатах Base (`MAPS:12`; `ServerScriptService/Services/StationBuilder:2-7`).

## Что не проверено

- Точные геометрические размеры Base здесь не приведены; источник — сама модель `ServerStorage/Stations/Base`.

## Кадры

![../_attachments/stn_base__01_platform-overview.png](../_attachments/stn_base__01_platform-overview.png)
*Платформа от торца: пути по краю, колонны, лавки вестибюля, навигация на полу.*

![../_attachments/stn_base__02_turnstiles-hall.png](../_attachments/stn_base__02_turnstiles-hall.png)
*Зал перед турникетами: указатели линий и выходов, турникеты с зелёными стрелками, схема маршрута, касса.*

![../_attachments/stn_base__05_concourse-vending.png](../_attachments/stn_base__05_concourse-vending.png)
*Проход из прикассового зала: торговые автоматы, лестница с ограждением, часы, вывеска `改札口`.*

*Съёмка 2026-12-09 в редакторе, статика модели: это не станция в заезде.*