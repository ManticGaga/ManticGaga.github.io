---
title: "Обучение — TutorialService и Tutorial2"
description: "Обучение — обучающая стоянка перед основными станциями."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Обучение — обучающая стоянка перед основными станциями. Сценарий в `Services/TutorialService` и дочернем `Tutorial2`; модель `Stations/Tutorial/Tutorial2` клонируется `TrainTransit.LoadStation`.

**Связи:** [[stations/unique/tutorial2|Tutorial2]], [[systems/contracts|Contracts]], [[items/index|Items]], `ServerScriptService/Services/TutorialService`

## Что известно

- У обучающей стоянки нет таймера и смерти снаружи: логика в `TutorialService`, не в `StationStateMachine` (`ServerScriptService/Services/TutorialService:1-3`).
- Tutorial1 (архивный): прибытие → стойка с фотоаппаратом по промпту `TutorialStand` → заказ «Сфотографируй красный манекен» → снимок → деньги → стеклянная дверь открывается по `DoorShare` живых → тёмный коридор → эскалатор → поезд (`TutorialService:4-9`).
- Поезд вызывает игрок: после открытия двери кнопка «Отправление» вызывает `StationStateMachine:SetExternalDeparture`; не успевших сажаем в вагон, на обучении не умирают (`TutorialService:8-9`).
- Клиенту — remote `Tutorial`: `("Title", key)`, `("Hint", key, time, slot)`, `("Call", { keys })`, обработчик в `Controllers/Tutorial` (`TutorialService:10`).
- Tutorial2 активен; в Studio в режиме Run едет вместо станций при `Tutorial.StudioTry`; модель лежит в `Stations/Tutorial/Tutorial2` (`TutorialService:11`; `Docs/MAPS:28-30`).
- Заказы обучения: `TutorialMannequin` 10 000, `TutBoard` 6 000, `TutPlatform` 6 000 (`Docs/QUESTS:68-69`).

## Что не проверено

- Детальный сценарий `Services/TutorialService/Tutorial2` не читался; при расхождении источник — модуль.