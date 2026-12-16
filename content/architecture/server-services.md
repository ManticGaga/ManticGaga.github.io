---
title: "Архитектура — серверные сервисы"
description: "Каталог модулей ServerScriptService/Services: 22 ModuleScript загружаются ServerScriptService/Main по ORDER, ещё два (TeleportHandler, StationBuilder) требуются активными сервисами."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Каталог модулей `ServerScriptService/Services`: 22 ModuleScript загружаются `ServerScriptService/Main` по `ORDER`, ещё два (`TeleportHandler`, `StationBuilder`) требуются активными сервисами, но не входят в `ORDER`. Ответственности подтверждены чтением Source конкретных модулей, а не списком имён.

**Связи:** [[architecture/overview|Overview]], [[architecture/runtime-flow|RuntimeFlow]], [[systems/station-builder|StationBuilder]], `ServerScriptService/Main`

## Статусы

- `active` — модуль в `Main.ORDER` (`ServerScriptService/Main:7-35`) или прямо требуется активным сервисом (для `TeleportHandler`/`StationBuilder`).
- `unknown` — требование/использование не подтверждено точечным чтением.
- `disabled` — в этом каталоге не найден; выключенные *карты* описаны отдельно в [[stations/modular/postoffice|PostOffice]].

## Каталог

| Roblox path | Ответственность и границы (по Source) | Wiki links | Статус |
|---|---|---|---|
| `ServerScriptService/Services/DataService` | Профиль в DataStore: `wallet/bank/flags/upgrades/loadout/stars/…`; pcall+ретраи, лидерборды; не пишет до загрузки (`DataService:1-3,33`) | [[systems/economy\|EconomyBankProgression]] | active |
| `ServerScriptService/Services/InteractionService` | ProximityPrompt: создание, серверная проверка «жив/дистанция», разводка тегов станции в сигналы (`InteractionService:1-2`) | [[stations/base\|Base]] | active |
| `ServerScriptService/Services/ZoneService` | Зоны — Part с тегом `Zone` и атрибутом `Zone`; шлёт `ZoneEntered`/`ZoneLeft` (`ZoneService:1-2`) | [[systems/contracts\|Contracts]] | active |
| `ServerScriptService/Services/CharacterService` | Скорость шага/бега/приседа, выносливость, фонарь; клиент шлёт только намерение (`CharacterService:1-2`) | [[items/index\|Items]] | active |
| `ServerScriptService/Services/EconomyService` | Деньги заезда, статус Alive/Dead/Exited, смерть, ящики, турникет, передача, оплата за другого (`EconomyService:1-2`) | [[systems/economy\|EconomyBankProgression]] | active |
| `ServerScriptService/Services/HealthService` | Атрибут `HP` 0..`Health.Max`, меняет только сервер; урон до 0 → `EconomyService:Kill` (`HealthService:1-3`) | [[systems/economy\|EconomyBankProgression]] | active |
| `ServerScriptService/Services/TrainTransit` | Вагон, `LoadStation`, переезд, затемнение/тряска/телепорт; клиент рисует ход через `TransitFx` (`TrainTransit:1-4`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `ServerScriptService/Services/ItemService` | Инвентарь, шкафчики, фотоаппарат, броски, миска, мешок, плёнка (`ItemService:1-2`) | [[items/index\|Items]] | active |
| `ServerScriptService/Services/WeaponService` | Пистолет Леса: Tool без слота, сервер сам считает патроны и проверяет луч/стену; HitHandler задаёт Zombie (`WeaponService:2-7`) | [[owners/zombie\|Zombie]] | active |
| `ServerScriptService/Services/TraverseService` | Точки с тегом `Traverse` (`Vault/Crawl/Climb/Vent`), сервер ведёт корень; клиент ведёт путь по remote `Traverse` (`TraverseService:2-10`) | [[stations/base\|Base]] | active |
| `ServerScriptService/Services/ContractService` | Пулы заказов по станциям, три карточки, кооп/предательство, сигналы выполнения (`ContractService:1-4`) | [[systems/contracts\|Contracts]] | active |
| `ServerScriptService/Services/ShopService` | Ларёк в депо: расходники на заезд, улучшения навсегда, билет последнего рейса (`ShopService:1-2`) | [[items/index\|Items]] | active |
| `ServerScriptService/Services/BankService` | 4 банкомата депо; депозит/снятие только не в заезде, у банкомата (`BankService:1-3,36-50`) | [[systems/economy\|EconomyBankProgression]] | active |
| `ServerScriptService/Services/IntroService` | Интро по флагу профиля и настройки громкости (`IntroService:1-4`) | [[systems/tutorial\|Tutorial]] | active |
| `ServerScriptService/Services/LeaderboardService` | Доски депо, обновление раз в `Economy.LeaderboardInterval`; на стене `Richest/ReachedEnd/Stars` (`LeaderboardService:1-11`) | [[systems/economy\|EconomyBankProgression]] | active |
| `ServerScriptService/Services/Announcer` | Объявления и трансляции «Замрите/Погасите свет/Тишина» с проверкой нарушений (`Announcer:1-2`) | [[systems/contracts\|Contracts]] | active |
| `ServerScriptService/Services/PingService` | Метки Q «Опасность/Предмет/Сюда/Ящик», эмоции B; мёртвые ставят реже (`PingService:1-2`) | [[architecture/client-controllers\|ClientControllers]] | active |
| `ServerScriptService/Services/SfxService` | Сигналы → remote `Sfx` (имя, позиция); фактически звук играет клиент (`SfxService:1-3`) | [[architecture/client-controllers\|ClientControllers]] | active |
| `ServerScriptService/Services/StationStateMachine` | Таймлайн стоянки, кнопка отправления, отсчёт, хозяин, турникет (`StationStateMachine:1-2,179-231`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `ServerScriptService/Services/LobbyService` | Лобби и телепорты внутри игры; машина состояний зоны, хост, пати (`LobbyService:1-12`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `ServerScriptService/Services/TutorialService` | Обучающая стоянка без таймера и смерти снаружи; сценарий в дочернем `Tutorial2` (`TutorialService:1-3,11`) | [[systems/tutorial\|Tutorial]] | active |
| `ServerScriptService/Services/RunService_` | Заезд: обучение, станции `Metro.Variants`, переезды, финал/депо, голосование (`RunService_:1-6`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `ServerScriptService/Services/TeleportHandler` | Надёжный телепорт пати: один `TeleportAsync`, повтор с тем же access code, watchdog (`TeleportHandler:1-5`) | [[architecture/runtime-flow\|RuntimeFlow]] | active (требуется LobbyService) |
| `ServerScriptService/Services/StationBuilder` | `Base` + вариант в сокеты, палитра/свет, аномалии (`StationBuilder:1-8`) | [[systems/station-builder\|StationBuilder]] | active (требуется TrainTransit/StationStateMachine) |

## Что не проверено и границы

- Причины отсутствия `TeleportHandler` и `StationBuilder` в `Main.ORDER` не разбирались; они помечены active по прямым `require` в других сервисах, а не по бутстрапу.
- Числа таймингов/лимитов здесь не перечислены — брать из `ReplicatedStorage/Shared/BalanceConfig` и исходников строк.
- `disabled` для сервисов не найден; выключенные станции — отдельная тема (PostOffice, Intro).