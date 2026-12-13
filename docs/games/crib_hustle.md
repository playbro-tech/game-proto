# Crib Hustle

## Общее

- Поле 5x3, 20 линий, выигрыш слева направо с первого барабана
- Все суммы в минимальных единицах валюты, как баланс
- Базовая ставка = `bet_per_line` x 20
- Координаты: `x` барабан слева с 0, `y` ряд сверху с 0. Поле приходит по барабанам: `[барабан][ряд]`
- Следующее действие всегда `context.actions[0]`, режим экрана `context.current`: `spins` или `freespins`

## Символы

| id | символ |
|---|---|
| 0 | Wild (disco ball), сам не платит, заменяет всё кроме скаттера, на 1 барабане не бывает. У каждого вайлда есть множитель |
| 30 | Scatter (money gun), платит от ставки в любом месте поля, 3+ запускают фриспины |
| 20, 21, 22, 23 | Baby Rocker, Glamour Girl, Punk, Business |
| 10, 11 | Duck, Milk Bottle |
| 1, 2, 3, 4 | A, K, Q, J |

## Действия

| действие | аргументы | что делает |
|---|---|---|
| `spin` | `bet_per_line`, `lines` (20), `ante_bet` | обычный спин |
| `buy_spin` | `bet_per_line`, `lines`, `feature_id` | покупка фриспинов |
| `freespin_init` | нет | старт серии |
| `freespin` | нет | один фриспин |
| `freespin_stop` | нет | выход из серии |

`lines`: только 20, можно не слать. Другое значение: ошибка, ставка не списывается.

`ante_bet`:

| значение | цена | что даёт |
|---|---|---|
| `scatter` | 1.25 ставки | чаще скаттеры |
| `wild` | 1.5 ставки | чаще вайлды |
| пусто или `none` | 1 ставка | без ante |

Другое значение `ante_bet`: `API_PROTOCOL_ERROR`, ставка не списывается. Выигрыш с ante считается от базовой ставки.

`feature_id` в `buy_spin`:

| id | покупка | цена в ставках |
|---|---|---|
| 1 | Standard Buy | 100 |
| 2 | Super Buy | 500 |
| 3 | Mystery Buy | 200, внутри 75 % Standard, 25 % Super |

Без `feature_id` покупается Standard. Неизвестный `feature_id`, плохой `bet_per_line`, `ante_bet` вместе с покупкой, покупка во фриспинах или на подарочном спине: ошибка, ставка не списывается.

## settings (ответ на start)

| поле | что значит |
|---|---|
| `paytable` | выплаты. `type` `lb`: `multiplier` x `bet_per_line` = выигрыш линии за `occurrences` символов. `type` `tb` у скаттера: `multiplier` x базовая ставка. Строки скаттера с `trigger` `freespins` показывают, сколько фриспинов дают 3, 4, 5 скаттеров |
| `bet_factor` | 20 |
| `buy_features` | покупки: `id`, `price` (в базовых ставках), `name`. У Mystery `params.choice` [1, 2]: чем может обернуться |
| `buy_freespin` | `bet_multiplier` 1, не использовать. Цены брать из `buy_features` |

Линии приходят в `settings.paylines` (поле ядра, в proto его нет): 20 строк по 5 рядов, номер линии = индекс + 1.

## context

| поле | когда | что значит |
|---|---|---|
| `actions` | всегда | следующее действие |
| `current` | всегда | `spins` или `freespins` |
| `spins` | `current` = `spins` | ответ спина |
| `freespins` | `current` = `freespins` | ответ фриспина |
| `buy_feature_data` | от `buy_spin` до `freespin_stop` | `type` что реально куплено (1 Standard или 2 Super, у Mystery уже разыгранное), `name` (у Mystery вида `Mystery Buy: Super Buy`) |

В `context` приходят ещё служебные поля ядра, которых нет в proto: `last_action`, `version`, `math_version`, `is_buy_spin`, `buy_spin_active`, `is_service`, `cashbox_url`, `last_args`. На них не опираться.

## spins

| поле | что значит |
|---|---|
| `round_bet` | базовая ставка. Ante и цена покупки сюда не входят. После `freespin_stop` 0 |
| `round_win` | выигрыш этого спина: линии и скаттер |
| `bet_per_line` | ставка линии |
| `winline` | выигрыши по линиям: `symbol`, `amount`, `positions` (клетки комбинации), `line` (1-20). Скаттер сюда не входит |
| `screen_result.reels` | символы поля, 5 барабанов по 3 |
| `screen_result.symbol_win` | то же, что `winline` |
| `screen_result.scatters` | скаттеры на поле: `symbol` 30, `amount` (выплата скаттера), `positions`. На спине, который запускает фриспины, ещё `trigger` 1 (FREESPINS) и `freespins` 10, 12 или 15 за 3, 4, 5 скаттеров |
| `multipliers` | вайлды на поле: `placement` (`position`, `value`), `matrix_placement` (0 где нет вайлда), `total_multiplier` (сумма всех множителей на поле) |
| `events` | `{type: 6, name: scatter_anticipation, updated_positions}`, когда на поле 2 и больше скаттеров. `{type: 5, name: freespins_stop}` после `freespin_stop` |
| `max_win` | спин дошёл до максвина: `value` (10000 ставок, сумма), `cut`. У последней линии `trigger` 3 (MAXWIN), фриспины не запускаются |

Множитель вайлда: в обычной игре 1-5. Линия через вайлды платит выплату из `paytable`, умноженную на сумму множителей вайлдов этой линии. Пример: на линии вайлды x2 и x3, линия платит x5. `total_multiplier` для расчёта линий не использовать.

Покупка: `buy_spin` показывает настоящий спин с 3-5 скаттерами, линии и скаттер на нём платят, этот выигрыш идёт в серию. Дальше `freespin_init`.

## freespins

| поле | что значит |
|---|---|
| `round_bet` | базовая ставка, с которой начата серия |
| `round_win` | выигрыш этого фриспина |
| `total_win` | выигрыш серии вместе с выигрышем спина, который её запустил. Приходит уже на `freespin_init` |
| `bet_per_line` | ставка линии |
| `rounds_left` | сколько фриспинов осталось |
| `rounds_granted` | сколько выдано в этом ответе: 10/12/15 на `freespin_init`, при ретриггере по 1 за каждый скаттер, иначе 0 |
| `rounds_total` | сколько фриспинов выдано за серию всего |
| `winline` | линии этого фриспина, как в `spins`. Плюс скаттеры: на `freespin_init` скаттеры старта с `trigger` 1, при ретриггере с `trigger` 2 и `freespins` |
| `screen_result.reels` | символы поля |
| `screen_result.symbol_win` | линии этого фриспина, без скаттеров |
| `screen_result.scatters` | на `freespin_init` скаттеры старта с `trigger` 1, при ретриггере с `trigger` 2 и `freespins` |
| `multipliers` | все вайлды серии с множителями, как в `spins` |
| `events` | только на `freespin_init`: `{type: 5, name: freespins_start}` и селектор `{type: 3, name: pre_freespin_selector, value, target_type, symbols, updated_positions}` |
| `feature_modifiers` | правила серии, приходят на каждом фриспине: `symbol_win_multiplier` и `sticky_symbols` |
| `max_win` | серия дошла до максвина: `value` (10000 ставок, сумма), `cut`. Серия кончается сразу |

Селектор на старте серии выбирает символы и множитель до конца серии:

| `target_type` | символы |
|---|---|
| `one_symbol` | один символ |
| `all_high` | 20, 21, 22, 23 |
| `all_mid` | 10, 11 |
| `all_low` | 1, 2, 3, 4 |
| `all_paying` | все платящие |

`value` 2, 3, 5 или 10. `updated_positions` в событии: клетки с этими символами на поле, которое запустило серию.

`feature_modifiers`:
- `symbol_win_multiplier`: `value`, `target_type`, `symbols` как у селектора. Линия этих символов платит x `value`
- `sticky_symbols`: `symbols` [0], `positions`. Вайлды остаются на месте со своим множителем до конца серии

Вайлды во фриспинах: на каждом фриспине могут добавиться новые на барабанах 2-5. Множитель 1, 2, 3, 4, 5, 7, 10 или 20. Линия платит: выплата из `paytable` x сумма множителей вайлдов на линии x `value` селектора, если символ линии в селекторе.

Super Buy: с первого фриспина весь 3 барабан закрыт липкими вайлдами, селектор всегда `all_paying`.

Ретриггер: каждый скаттер во фриспине добавляет 1 фриспин. Скаттер во фриспинах не платит.

Максвин: `rounds_left` после него может остаться больше 0, конец серии определять по `actions[0]` = `freespin_stop`.

Деньги: выигрыш спина, который запустил серию (или спина покупки), и выигрыш всех фриспинов приходят на баланс одним зачислением на последнем фриспине. `freespin_stop` деньги не двигает, после него `current` = `spins`, в `spins.screen_result` поле спина, который запустил серию.

## Тестовые сценарии

Не на проде можно передать в `spin` или `buy_spin` аргумент `cheat` с id сценария. С `ante_bet` не работает. Сценарии бонуса ведут всю серию фриспинов.

| id | что |
|---|---|
| `CH_01_NO_WIN` | без выигрыша |
| `CH_02_LOW_WIN`, `CH_03_MID_WIN`, `CH_04_HIGH_WIN` | малый, средний, большой выигрыш |
| `CH_05_MULTI_LINES` | несколько линий |
| `CH_06_ONE_WILD`, `CH_07_TWO_WILDS`, `CH_08_FOUR_WILDS` | вайлды с множителями |
| `CH_09_TWO_SCATTERS_NO_BONUS` | 2 скаттера, антиципация без бонуса |
| `CH_10_FS_3_SCATTERS_ONE_STICKY_WILD` | 3 скаттера, серия с липким вайлдом |
| `CH_11_FS_4_SCATTERS_FOUR_STICKY_WILDS_RETRIGGER` | 4 скаттера, липкие вайлды, ретриггер |
| `CH_12_SUPER_BUY_MAX_WIN` | Super Buy до максвина, слать с `feature_id` 2 |
