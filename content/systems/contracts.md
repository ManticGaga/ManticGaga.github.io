---
title: "Заказы (контракты) — пулы, типы и выполнение"
description: "Система заданий на стоянке: Services/ContractService выдаёт три карточки на открытии дверей, активен один заказ; выполнение идёт через сигналы."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Система заданий на стоянке: `Services/ContractService` выдаёт три карточки на открытии дверей, активен один заказ; выполнение идёт через сигналы. Награды и пулы — `Docs/QUESTS` и `BalanceConfig.Contracts.Rewards`.

**Связи:** [[stations/modular/factory|Factory]], [[stations/modular/tunnels|Tunnels]], [[stations/modular/postoffice|PostOffice]], [[systems/economy|EconomyBankProgression]], `ServerStorage/Dev/Docs/QUESTS`

## Механика выдачи

- Все виды (`Kind`): `Bring`, `Photo`, `Action`, `Zone`, `Crates`, `Coop`, `Betrayal`, `Near`, `Lure`, `Route` (`ServerStorage/Dev/Docs/QUESTS:6-7`; `Services/ContractService:27-29`).
- При открытии дверей — 3 карточки; активных максимум 1 (`Contracts.MaxActive`); «брокер»: взял одну — остальные уходят (`QUESTS:9-12`).
- Выполнение → новая подборка через 10 с; отказ → новая карточка через 20 с; срочный заказ ×1.5, платят первому (`QUESTS:12-13`).
- Кооп — только в группе, платят каждому, 1 на станцию; предательский «Неизвестный номер» со 2-й станции, шанс 35%, в соло заменяется «странным» (`QUESTS:14-16`).

## Пулы по станциям

- Factory: `Bolts`, `PhotoSign`, `PhotoStatueFar`, `LightSwitch`, `NearStatue`, `PhotoStatueNear`, `Toolbox`, `BagStatue`, `CoopPart` (`QUESTS:18-29`).
- PostOffice (выключен): `Parcels`, `Letter`, `BreakBottle`, `FeedWarden`, `PhotoWardenEating`, `LureWarden`, `Box17`, `StealKeys`, `CoopKeys` (`QUESTS:31-42`).
- Tunnels: `Lantern`, `PassThrough`, `StandAtSwitch`, `Inspection`, `PhotoShadow`, `CoopShadowPass` (`QUESTS:44-52`).
- Any: `OpenCrates`, `PhotoAnomaly`, `ShareEnergy`, `EscortToolbox` (`QUESTS:54-60`).
- Предательские `B_*`, странные `S_*`, обучающие `TutorialMannequin`/`TutBoard`/`TutPlatform` (`QUESTS:62-69`).

## Ждёт решения владельца

- Рогалик v2 добавляет классовые задания в пул станции; конкретные классы и их задания ещё не выбраны — это открытое решение владельца (`ServerStorage/Dev/Docs/DESIGN:11-19,41-47`).

	(?) Какие классы и их задания войдут в пул станции.

## Что не проверено

- Точные награды по каждому id сверять с `BalanceConfig.Contracts.Rewards`, а не с этой страницей.