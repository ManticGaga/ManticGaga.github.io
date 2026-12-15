---
title: "Экономика, банк и прокачка — единая система профиля"
description: "Три связанные подсистемы: деньги заезда (EconomyService), постоянный профиль и DataStore (DataService), банк депо (BankService) и магазин улучшений (ShopService)."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Три связанные подсистемы: деньги заезда (`EconomyService`), постоянный профиль и DataStore (`DataService`), банк депо (`BankService`) и магазин улучшений (`ShopService`). Числа — `BalanceConfig`; правила — `Docs/PROGRESSION`.

**Связи:** [[systems/contracts|Contracts]], [[items/index|Items]], [[systems/tutorial|Tutorial]], `ServerStorage/Dev/Docs/PROGRESSION`

## ФАКТ — валюта и профиль

- Профиль `DataService`: `{ wallet, bank, flags, upgrades, loadout, stars, bestExit, reachedEnd, ticket, audio }` (`ServerStorage/Dev/Docs/PROGRESSION:4-5`; `Services/DataService:15-26`).
- `EconomyService` хранит деньги заезда в атрибуте `RunMoney`, считает статус Alive/Dead/Exited, смерть, ящики и турникет (`Services/EconomyService:1-2,32-61`).
- Смерть в заезде сжигает кошелёк (`Bank.BurnWalletOnDeath`), счёт банка цел; деньги заезда при выходе уходят в кошелёк (`PROGRESSION:7-10`).
- Банк: 4 банкомата `Depot/Depot_Bank/ATM1..4`; депозит — весь кошелёк минус `Bank.DepositFee` 5 000, снятие бесплатно и только не в заезде (`Services/BankService:1-3,36-50`; `PROGRESSION:9`).

## ФАКТ — прокачка

- Постоянные улучшения `Shop.Upgrades`: Фонарь II/III, Батарея I/II, Sneakers, PhoneCase, Backpack — цены и эффекты в `PROGRESSION:12-21`.
- HP 100, реген 4/с после 10 с без урона; нокаут: Downed, `ReviveHold 3 с`, HP 50, `BleedOut 30 с`, раз за заезд (`PROGRESSION:23-26`).
- Бейджи `HomeComing`/`ReachedEnd` имеют ID 0 (не созданы); звёзды за «Последний рейс» обнуляют кошелёк; лидерборды OrderedDataStore: `Richest`, `BestExit`, `ReachedEnd`, `Stars` (`PROGRESSION:28-31`).
- Билет «Последний рейс» 1 000 000 ₽; смерть сжигает билет (`PROGRESSION:33-35`). Выход сейчас бесплатный (`Run.TurnstilePrice = 0`) (`PROGRESSION:37-39`).

## UNCONFIRMED

- `PhoneCase`: база и улучшение дают `MaxActive = 1` — помечено как требующее проверки (`PROGRESSION:20`).
- Рогалик меняет длину заезда/побег/магазин — это ЦЕЛЬ, не текущее поведение (`Docs/DESIGN:1-5,27-31`).