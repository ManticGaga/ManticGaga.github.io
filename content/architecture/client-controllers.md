---
title: "Архитектура — клиентские контроллеры"
description: "Каталог 33 ModuleScript в StarterPlayer/StarterPlayerScripts/Controllers, загружаемых ClientMain по ORDER (:Init всем, затем :Start)."
---



*Черновик: страница собрана по проектной документации и по коду. Сплошной сверки с игрой не было — числа могут измениться.*

**Кратко:** Каталог 33 ModuleScript в `StarterPlayer/StarterPlayerScripts/Controllers`, загружаемых `ClientMain` по `ORDER` (`:Init` всем, затем `:Start`). Клиент только рисует и сообщает намерения; решения принимает сервер.

**Связи:** [[architecture/overview|Overview]], [[architecture/server-services|ServerServices]], [[architecture/runtime-flow|RuntimeFlow]], `StarterPlayer/StarterPlayerScripts/ClientMain`

## Статусы

- `active` — имя входит в `ClientMain.ORDER` (`ClientMain:4`); `disabled`/`unknown` в этом каталоге не найдены.
- Граница: контроллеры не меняют деньги, смерть, выполнение заказов и взгляд Статуи — только визуал/ввод.

## Каталог

| Roblox path | Ответственность и границы (по Source) | Wiki links | Статус |
|---|---|---|---|
| `StarterPlayer/StarterPlayerScripts/Controllers/Localizer` | Перевод серверных строк (всегда ru) на язык игрока; свои строки уже локализованы (`Localizer:2-4`) | [[architecture/shared-modules\|SharedModules]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/AudioSettings` | Ползунки «Музыка/Звук» из атрибутов профиля; remote в IntroService; `Duck` для интро (`AudioSettings:2-6`) | [[systems/economy\|EconomyBankProgression]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Movement` | Шаг/бег/присед, перемах через низкую преграду; в депо стандартное управление (`Movement:2-4`) | [[architecture/server-services\|ServerServices]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/MoveInertia` | Короткая инерция шага; `WalkSpeed` не пишет — только сервер (`MoveInertia:2-7`) | [[architecture/server-services\|ServerServices]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/CameraFeel` | Визуальный слой камеры 1-го лица; не меняет `LookVector` (`CameraFeel:2-7`) | [[guides/statue\|Statue]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Camera_` | Камера 1-го лица, эффекты переезда; в лобби обычная (`Camera_:2-4`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Flashlight` | F — фонарик (через ItemService) и индикатор батарейки (`Flashlight:2`) | [[items/index\|Items]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Interaction` | Отчёт камеры серверу (взгляд, фото), G — бросить, V — толчок (`Interaction:2`) | [[guides/statue\|Statue]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Phone` | Телефон нулевых: экран, заказы, «+15 с», итог станции; модель из `RS/Assets` (`Phone:2-8`) | [[systems/contracts\|Contracts]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Ping` | Метки Q и колесо эмоций B, значки над головами (`Ping:2`) | [[architecture/server-services\|ServerServices]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/HUD` | Деньги, текущий заказ, станция/время, отсчёт, Диктор, тосты, смерть, выносливость (`HUD:2`) | [[systems/economy\|EconomyBankProgression]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Panels` | Окна депо, пульт Диктора, концовка, голосование после 4-й стоянки (`Panels:2-3`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/StationAmbience` | Свет/звук станции по профилю; `Enabled` ламп не трогает (`StationAmbience:2-4`) | [[stations/base\|Base]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/MobileButtons` | Раскладка сенсорных кнопок дугой, обход лимита CAS в 7 кнопок (`MobileButtons:2-4`) | — | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Sounds` | Короткие звуки событий; эмбиент/щелчки — в `StationAmbience` (`Sounds:2-6`) | [[architecture/server-services\|ServerServices]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/WagonDoors` | Вид створок; сервер меняет только `CanCollide` (`WagonDoors:2-5`) | [[architecture/server-services\|ServerServices]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/WagonPanel` | Вид кнопки отправления по `RunState.CountdownEnd` (`WagonPanel:2-5`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/PhotoFlash` | Вспышка фото светом, только вид, без игровых последствий (`PhotoFlash:2-8`) | [[items/index\|Items]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Footsteps` | 3D-звук шагов по `MoveState` и `Shared/Surfaces` (`Footsteps:2-3`) | [[architecture/shared-modules\|SharedModules]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/PhoneOthers` | Чужой открытый телефон по атрибуту `PhoneLight`; свой не рисует (`PhoneOthers:2-6`) | [[items/index\|Items]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/TraverseFx` | Подача траверса: камера/звук, путь ведёт клиент по remote (`TraverseFx:2-7`) | [[architecture/server-services\|ServerServices]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Ghost` | Призрак выбывшего: пол и скрытие потолка только у себя (`Ghost:2-3`) | [[systems/economy\|EconomyBankProgression]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/HeldItem` | Копия предмета у камеры; серверный Tool у себя скрыт (`HeldItem:2-5`) | [[items/index\|Items]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/StatueEye` | Глаз Статуи как телеграф ярости по атрибуту `Watched` (`StatueEye:2-5`) | [[guides/statue\|Statue]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/LobbyPanel` | Панель пати: состав, хост, таймер, «Сойти», «Отправить сейчас», пропуск обучения (`LobbyPanel:2-6`) | [[architecture/runtime-flow\|RuntimeFlow]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/FearText` | Многослотовые надписи-эффекты (центр/toast/timer) (`FearText:2-7`) | — | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Tutorial` | Звонок/подсказки обучения по remote `Tutorial`; `Task`/`Mark` для Tutorial2 (`Tutorial:2-7`) | [[systems/tutorial\|Tutorial]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Pistol` | Вид пистолета, LocalServer-проверка луча и отправка серверу (`Pistol:2-8`) | [[owners/zombie\|Zombie]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Health` | Полоска HP, красная вспышка, «низкое» по атрибуту игрока (`Health:2-4`) | [[systems/economy\|EconomyBankProgression]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/TrainMotion` | Ход поезда только как вид по `TransitFx`; поезд физически не движется (`TrainMotion:2-7`) | [[architecture/server-services\|ServerServices]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Spider` | Вид паука/паутины/коконов и экраны `SpiderStuck`/`SpiderCaptiveUntil` (`Spider:2-8`) | [[owners/spider\|Spider]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Knock` | Экран нокаута по `Status=Downed` и `DownedUntil` (`Knock:2-3`) | [[systems/economy\|EconomyBankProgression]] | active |
| `StarterPlayer/StarterPlayerScripts/Controllers/Intro` | Кадры интро, пропуск → remote `IntroDone`; только в лобби (`Intro:2-4`) | [[systems/economy\|EconomyBankProgression]] | active |

## Что не проверено и границы

- `disabled`/`unknown` среди контроллеров не найдены: все 33 имени в `ClientMain.ORDER`. Это не означает, что каждый сценарий запускался в плейтесте; поведение проверялось только чтением Source.
- Числа анимаций/FOV/задержек не перечислены — источник `BalanceConfig` и строки модулей.