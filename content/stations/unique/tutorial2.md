---
title: "Tutorial2 — обучающая станция"
description: "Tutorial2 — активная обучающая станция в ServerStorage/Stations/Tutorial; сценарий живёт в Services/TutorialService/Tutorial2, баланс — в Tutorial.T2."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** `Tutorial2` — активная обучающая станция в `ServerStorage/Stations/Tutorial`; сценарий живёт в `Services/TutorialService/Tutorial2`, баланс — в `Tutorial.T2`. Всегда первая в заезде.

**Связи:** [[systems/tutorial|Tutorial]], [[stations/base|Base]], `ServerStorage/Dev/Docs/MAPS`, `ServerScriptService/Services/TutorialService`

## Что известно

- Tutorial2 — активное обучение; сценарий `Services/TutorialService/Tutorial2`, баланс `Tutorial.T2` (`ServerStorage/Dev/Docs/MAPS:28-29`).
- Tutorial2 всегда первое в заезде: `FixedOrder = true`, `BeforeTutorial = {}` (`MAPS:32-35`).
- Стоянка обучения идёт в `TutorialService`, а не в `StationStateMachine`: без таймера и смерти снаружи (`ServerScriptService/Services/TutorialService:1-3`).
- В Studio в режиме Run едет вместо обычных станций при `Tutorial.StudioTry` (`TutorialService:11`); модель клонируется напрямую `TrainTransit.LoadStation` (`TutorialService:2-3`).
- **Tutorial1 не активен:** сценарий описан в `TutorialService:4-10`, но модель лежит в бэкапе `Dev/TutorialSwitchBackup_2026_11_14` (`Docs/MAPS:28-30`). В заезде используется Tutorial2.

## Что не проверено

- Сценарий `Tutorial2` детально не читался; для шагов обучения см. страницу [[systems/tutorial|Tutorial]] и исходник модуля.