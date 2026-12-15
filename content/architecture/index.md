---
title: "Архитектура"
description: "Слои кода, порядок загрузки, серверные сервисы, клиентские контроллеры и общие модули — в том числе единственное место для чисел баланса и строк."
---


**Кратко:** сервер решает всё; клиент показывает и отправляет намерения; общие модули — единственное место для чисел баланса и строк.

| Страница | О чём | Статус |
|---|---|---|
| [[architecture/overview\|Обзор]] | слои, точки входа, правила границ | черновик |
| [[architecture/runtime-flow\|Поток выполнения]] | старт, лобби, заезд, стоянка, профиль | черновик |
| [[architecture/server-services\|Серверные сервисы]] | 22 ModuleScript в `ORDER` | черновик |
| [[architecture/client-controllers\|Клиентские контроллеры]] | `ClientMain` и `Controllers` | черновик |
| [[architecture/shared-modules\|Общие модули]] | `BalanceConfig`, `Strings`, `Types`, `Remotes` | черновик |

## Инварианты, которые нельзя нарушать

- Числа баланса — только `ReplicatedStorage/Shared/BalanceConfig`.
- Любая надпись игроку — через `Shared/Strings`, ключ сразу в `ru` + `en` + `es`; надписи в моделях — `Strings.WORLD_EN` / `WORLD_ES`.
- Код `--!strict`, без `_G`; сервис = ModuleScript с `:Init` / `:Start`.
- `require` из `execute_luau` даёт копию модуля: правки таблиц на игру не влияют, к живым сервисам — только `DevHook`.