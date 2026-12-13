# Outlaws Adventure 2

## Общее

- Поле 5x3, 15 линий, выигрыш слева направо
- Все суммы в минимальных единицах валюты, как баланс
- Множители номиналов (`*_multipliers`) в базовых ставках, базовая ставка = `bet_per_line` x 20
- Координаты: `x` барабан слева с 0, `y` ряд сверху с 0. Матрицы приходят по барабанам: `[барабан][ряд]`
- Следующее действие всегда `context.actions[0]`, режим экрана `context.current`: `spins` или `bonus`

## Символы

| id | символ |
|---|---|
| 0 | Wild, платит сам и заменяет 1-4, 10, 11, 20, 21 |
| 20, 21 | High 1, High 2 |
| 10, 11 | Mid 1, Mid 2 |
| 1, 2, 3, 4 | A, K, Q, J |
| 50 | Money, не платит по линиям |
| 51, 52, 53, 54 | Jackpot Mini, Minor, Major, Grand (20, 50, 100, 500 ставок) |

На поле бонуса id 0 значит пустая ячейка, вайлдов там нет.

## Действия

| действие | аргументы | что делает |
|---|---|---|
| `spin` | `bet_per_line`, `lines` (15), `ante_bet` | обычный спин |
| `buy_spin` | `bet_per_line`, `lines`, `feature_id` | покупка бонуса |
| `bonus_init` | нет | старт бонуса |
| `bonus_spin` | нет | один респин бонуса |
| `bonus_stop` | нет | выход из бонуса |

`ante_bet`:
- пусто или нет поля: обычный спин, цена 1 ставка
- `ante03`: цена 1.3 ставки, чаще Money
- `ante05`: цена 1.5 ставки, чаще Money, бонус может стать super
- другое значение: `CLIENT_ERROR`, ставка не списывается

`feature_id`: id из `settings.buy_features`. Неизвестный id или `bet_per_line` 0: `CLIENT_ERROR`, ставка не списывается.

Выигрыш всегда считается от базовой ставки, ante его не меняет.

## settings (ответ на start)

| поле | что значит |
|---|---|
| `paytable` | выплаты линий: `multiplier` x `bet_per_line` = выигрыш линии за `occurrences` символов |
| `paylines` | 15 линий, у каждой ряд на барабанах 1-5, номер линии = индекс + 1 |
| `bet_factor` | 20 |
| `buy_features` | 4 покупки: `id`, `price` в базовых ставках, `name`, у Mystery `params.choice` [1, 2, 4] |
| `buy_freespin` | не использовать, приходит из ядра с `bet_multiplier` 1 |
| `collector_vault` | состояния сейфа: `state`, `from`, `to` (сколько слитков, включительно). 0: 0, 1: 1-5, 2: 6 и больше (`to` 9999999) |

Покупки: 1 Standard 75, 2 Super 500, 3 Mystery 200, 4 Jackpots 700 ставок.

## context

| поле | когда | что значит |
|---|---|---|
| `actions` | всегда | следующее действие |
| `current` | всегда | `spins` или `bonus` |
| `spins` | `current` = `spins` | ответ спина |
| `bonus` | `current` = `bonus` | ответ бонуса |
| `buy_feature_data` | от `buy_spin` до `bonus_stop` | что куплено |

В `context` приходят ещё служебные поля ядра, которых нет в proto: `last_action`, `version`, `math_version`, `is_buy_spin`, `buy_spin_active`, `is_service`, `cashbox_url`, `last_args`. На них не опираться.

`buy_feature_data`:
- `type`: id купленной покупки, 1-4
- `name`: имя покупки
- `selected_type`: только у Mystery (`type` 3), что выпало: 1, 2 или 4

## spins

| поле | что значит |
|---|---|
| `round_bet` | списано за спин: ставка, ставка x 1.3 или x 1.5, или цена покупки |
| `round_win` | выигрыш линий этого спина |
| `bet_per_line` | ставка линии |
| `winline` | выигрышные линии: `symbol`, `amount`, `positions`, `line` (1-15) |
| `screen_result.reels` | символы поля, 5 барабанов по 3 |
| `screen_result.symbol_win` | то же, что `winline` |
| `screen_result.scatters` | только на спине, который запускает бонус: одна запись, `symbol` 50, `positions` всех Money и джекпотов, `trigger` 4 (BONUS) |
| `moneys_values` | сумма каждой ячейки с Money или джекпотом, 0 в остальных |
| `moneys_multipliers` | то же в базовых ставках: Money 1-15, джекпоты 20/50/100/500 |
| `collector_vault.total_money` | сколько слитков в сейфе, вместе с этим спином. Приходит всегда, пустой сейф = 0 |

Бонус запускается: 4 и больше Money всегда, 1-3 Money с шансом, покупка всегда. Признак запуска: `actions[0]` = `bonus_init` и запись в `scatters`.

Деньги на спине, который запускает бонус: `round_win` показывает выигрыш линий, но на баланс он не приходит. Он придёт вместе с бонусом в конце, см. `bonus.total_win`.

## bonus

Hold and Win: Money и джекпоты со спина остаются на местах, 3 респина, новый символ возвращает счётчик на 3.

| поле | что значит |
|---|---|
| `mode` | вид бонуса: `standard`, `super`, `buy_standard`, `buy_super`, `buy_jackpots` |
| `round_bet` | ставка спина или цена покупки, с которой начат бонус |
| `bet_per_line` | ставка линии |
| `round_win` | сколько стоит поле сейчас, с множителями рядов и поля |
| `total_win` | `round_win` + выигрыш линий спина, который запустил бонус. Эта сумма придёт на баланс в конце |
| `rounds_left` | сколько респинов осталось |
| `rounds_granted` | 3, если в этом ответе счётчик стал 3 (старт или новый символ), иначе 0 |
| `rounds_total` | сколько респинов сыграно |
| `screen_result.reels` | поле: 0 пусто, 50 Money, 51-54 джекпоты |
| `board.moneys` | сумма каждой ячейки, 0 в пустых |
| `board.moneys_multipliers` | то же в базовых ставках |
| `board.new_moneys` | символы, которые появились в этом респине: `position`, `value` (сумма) |
| `board.round_left` | то же, что `rounds_left` |
| `board.total_win` | сумма ячеек без множителей рядов и поля |
| `booster_a` / `booster_b` / `booster_c` | бустер этого респина, максимум один, см. ниже |
| `additional_multipliers` | множители заполненных рядов и поля, см. ниже |
| `max_win` | раунд дошёл до максвина: `value` (8000 ставок, сумма), `cut` (выигрыш обрезан) |
| `collector_vault.total_money` | сейф на момент запуска бонуса, в бонусе не меняется |

Бустеры, `type` совпадает с `BoosterType`, `value` всегда 0:
- `booster_a`, type 1: к 1-3 ячейкам прибавлен номинал, `targets[].value` = сколько прибавлено
- `booster_b`, type 2: в пустые ячейки добавлены 1-3 Money, `targets[].value` = сумма нового Money. Эти же ячейки есть в `board.new_moneys`
- `booster_c`, type 3: все Money с самым маленьким номиналом перекручены, `targets[].value` = новая сумма

`additional_multipliers`:
- `full_line_1`, `full_line_2`, `full_line_3`: ряд 1-3 заполнен, ячейки ряда идут x `value` (5, у super и buy_super 25)
- `full_board`: заполнено всё поле, к множителю ряда прибавляется `value`
- Пример standard: полный ряд x5, полное поле x(5 + 15)

Вид `buy_jackpots`: на поле появляются только джекпоты.

Конец бонуса:
- обычно: `rounds_left` = 0 или поле заполнено
- максвин: бонус кончается сразу, даже если респины остались
- иногда бонус продолжается после `rounds_left` 0: это доводка до максвина, в таких ответах `new_moneys` пустой и есть `booster_a`. Ориентироваться только на `actions[0]`

Деньги: `total_win` приходит на баланс на последнем `bonus_spin`, после него `actions[0]` = `bonus_stop`. `bonus_stop` деньги не двигает, после него `current` = `spins`.

## Чего игра не шлёт

- `context.freespins`
- `spins`: `cascade`, `multipliers`, `global_multiplier`, `max_win`, `random_event`, `events`
- `bonus`: `multipliers`, `global_multiplier`, `screen_result.symbol_win`, `screen_result.scatters`
- `buy_feature_data.unlocked_cells`
- Лестница джекпотов из GDD считается на фронте, данных для неё бэк не шлёт
