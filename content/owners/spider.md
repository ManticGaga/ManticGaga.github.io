---
title: "Паук — хозяин станции «Паутина»"
description: "Паук (Spider) — хозяин кастомной карты Spider; правило «НЕ ТРОГАЙ НИТИ»."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Паук (`Spider`) — хозяин кастомной карты Spider; правило «НЕ ТРОГАЙ НИТИ». Логово из нитей и липкой паутины, ловит и тащит в кокон (`ServerStorage/Dev/Docs/ENEMIES:35-36`).

**Связи:** [[stations/unique/spider|Spider]], [[items/index|Items]], `ServerStorage/Dev/Docs/ENEMIES`, `ServerScriptService/Monsters/Spider`

## Что известно

- Видит в радиусе 15 ст (Изнанка 17); Hear: будильник Strong, уточка/мышь/химсвет Weak (`ENEMIES:37`).
- Скорости: по земле 10, в погоне 18, спуск 24, рывок `Dash` 18 (`ENEMIES:38`).
- Нити рвутся: ножницы без сигнала, огонь (факел/зажигалка/ракетница); `ThreadRegrow = 45 с` (`ENEMIES:39`).
- Пойманный → кокон (`Captive = 60 с`, `RescueHold = 3 с`); вспышка фото/ракеты даёт `Flinch` (`Stun 2.5 с`, `FlareStun 4 с`) (`ENEMIES:40`).
- Контр: ножницы, огонь, вспышка, рычаг `SpiderSwitch` открывает поезд (`ENEMIES:41`).
- Spider — кастомная карта `SS/Stations/Custom/Spider` через `Dev/SpiderKit`, активна в заезде (`Docs/MAPS:26,33-35`).

## Что не проверено

- Внутренняя реализация `ServerScriptService/Monsters/Spider` не читалась; таблица ENEMIES — единственный источник чисел.