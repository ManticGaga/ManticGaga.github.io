---
title: "Предметы"
description: "Каталог предметов «100K TO LEAVE»: инструменты в руке, расходники ларька, девять гаджетов, станционные пикапы, лут ящиков и шкафчиков."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Каталог предметов «100K TO LEAVE» по `Docs/ITEMS`, `ItemService` и `BalanceConfig`: инструменты в руке, расходники ларька, девять гаджетов, станционные пикапы, лут ящиков и шкафчиков. Страница — указатель; числа и эффекты только из источников.

**Связи:** [[guides/statue|Statue]], [[owners/warden|Warden]], [[guides/shadow|Shadow]], [[owners/spider|Spider]], `ServerStorage/Dev/Docs/ITEMS`

## Инструменты и оружие

| Предмет | Что известно |
|---|---|
| `Flashlight` | 3 уровня, батарея 90/150/240 с |
| `Camera` | 5 кадров, +3 плёнка, `PhotoTaken` |
| `Flare` | 1 выстрел, 10 с `HeatSource` |
| `Pistol` | 18 патронов, 3 попадания в корпус зомби |
| `Lighter` | `Reach` 4.5, жжёт нити 2.5 с |
| `Torch` | `Fuel` 60 с, burner |
| `Keys` | ящик №17 Почтамта |

Источник строк — `ServerStorage/Dev/Docs/ITEMS:8-34`; модели в руке — `ServerStorage/RuntimeProps/Items` (`ITEMS:4-5`).

## Расходники ларька

| Предмет | Цена |
|---|---|
| `Film` | 5 000 |
| `Energy` | 8 000 |
| `Bag` | 10 000 |
| `Flare` | 25 000 |
| `Torch` | 12 000 |
| `Lighter` | 6 000 |
| `Insurance` | 15 000 |

Полный список и эффекты в `Docs/ITEMS:36-46`.

## Гаджеты (9 «странных» предметов)

| Предмет | Цена |
|---|---|
| `Mirror` | 9 000 (тег `StatueMirror`) |
| `Glowstick` | 3 000 |
| `WindupMouse` | 5 000 |
| `Chalk` | 4 000 |
| `Flour` | 2 500 |
| `Scissors` | 7 000 |
| `Alarm` | 6 000 |
| `Blindfold` | 8 000 |
| `Duck` | 4 000 |

Действия и реакции хозяев в `Docs/ITEMS:48-60`.

## Пикапы и добыча

| Предмет | Где встречается |
|---|---|
| `Bolt` | станционный пикап |
| `Toolbox` | станционный пикап |
| `StatuePart` | Factory |
| `Parcel` | PostOffice |
| `Letter` | PostOffice |
| `Lantern` | Tunnels |
| `Token` | Tunnels, снято 10.11 |

| Откуда | Что дают |
|---|---|
| Ящики | `Cash/Coins/Watch` — 500–2 500 ₽ и 2–3 предмета |
| Шкафчики | `Bottle`, `Bowl`, `Bag`, `Film`, `Energy` |

Станционные пикапы — `Docs/ITEMS:62-72`; лут ящиков и шкафчиков — `ITEMS:74-76`.

ЛКМ — использовать, G — бросить (`ITEMS:78-81`).

## Что не проверено

- `Docs/ITEMS:6` даёт 4 базовых слота и 5 с рюкзаком; заголовок `Services/ItemService:2` говорит «3 слота». Расхождение не разрешено — сверять с `BalanceConfig.Player.InventorySlots` и текущим кодом.