# Gifts and bonus rounds

Human translation: [Русский](../../ru/schema/bonuses.md).

Fields, types and presence conventions are described in the [schema reference](../schema-reference.md).

## GiftSpin

`common.v1.GiftSpin` · `proto/common/v1/gift_spin.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `bet` | `bet` | `int64` | implicit |
| 2 | `total_bet` | `totalBet` | `int64` | implicit |
| 3 | `total_win` | `totalWin` | `int64` | implicit |
| 4 | `left` | `left` | `int32` | implicit |
| 5 | `total` | `total` | `int32` | implicit |
| 6 | `status` | `status` | `string` | implicit |
| 7 | `is_previous_gift` | `isPreviousGift` | `bool` | implicit; deprecated |
| 8 | `paused` | `paused` | `bool` | optional |

## Bonus

`domain.v1.Bonus` · `proto/domain/v1/bonus.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `mode` | `mode` | `string` | optional |
| 2 | `round_bet` | `roundBet` | `int64` | implicit |
| 3 | `round_win` | `roundWin` | `int64` | implicit |
| 4 | `screen_result` | `screenResult` | `domain.v1.ScreenResult` | optional |
| 5 | `multipliers` | `multipliers` | `common.v1.Multipliers` | optional |
| 6 | `global_multiplier` | `globalMultiplier` | `common.v1.GlobalMultiplier` | optional |
| 7 | `bet_per_line` | `betPerLine` | `int64` | optional |
| 8 | `rounds_left` | `roundsLeft` | `int64` | implicit |
| 9 | `rounds_granted` | `roundsGranted` | `int64` | implicit |
| 10 | `rounds_total` | `roundsTotal` | `int64` | implicit |
| 11 | `total_win` | `totalWin` | `int64` | implicit |
| 12 | `max_win` | `maxWin` | `common.v1.MaxWin` | optional |
| 13 | `board` | `board` | `domain.v1.MoneyBoard` | optional |
| 14 | `collector_vault` | `collectorVault` | `domain.v1.CollectorVault` | optional |
| 15 | `booster_a` | `boosterA` | `domain.v1.Booster` | optional |
| 16 | `booster_b` | `boosterB` | `domain.v1.Booster` | optional |
| 17 | `booster_c` | `boosterC` | `domain.v1.Booster` | optional |
| 18 | `additional_multipliers` | `additionalMultipliers` | `repeated domain.v1.AdditionalMultiplier` | container |

## Freespins

`domain.v1.Freespins` · `proto/domain/v1/freespins.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `round_bet` | `roundBet` | `int64` | implicit |
| 2 | `round_win` | `roundWin` | `int64` | implicit |
| 3 | `winline` | `winline` | `repeated common.v1.WinData` | container |
| 4 | `cascade` | `cascade` | `repeated domain.v1.Cascade` | container |
| 5 | `multipliers` | `multipliers` | `common.v1.Multipliers` | optional |
| 6 | `global_multiplier` | `globalMultiplier` | `common.v1.GlobalMultiplier` | optional |
| 7 | `bet_per_line` | `betPerLine` | `int64` | optional |
| 8 | `rounds_left` | `roundsLeft` | `int64` | implicit |
| 9 | `rounds_granted` | `roundsGranted` | `int64` | implicit |
| 10 | `rounds_total` | `roundsTotal` | `int64` | implicit |
| 11 | `total_win` | `totalWin` | `int64` | implicit |
| 12 | `events` | `events` | `repeated common.v1.Event` | container |
| 13 | `feature_modifiers` | `featureModifiers` | `repeated common.v1.FeatureModifier` | container |
| 14 | `max_win` | `maxWin` | `common.v1.MaxWin` | optional |
| 15 | `screen_result` | `screenResult` | `domain.v1.ScreenResult` | optional |

## BuyFeature

`common.v1.BuyFeature` · `proto/common/v1/buy_feature.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `id` | `id` | `int32` | implicit |
| 2 | `price` | `price` | `int32` | implicit |
| 3 | `name` | `name` | `string` | optional |
| 4 | `params` | `params` | `common.v1.Params` | optional |

## BuyFreespin

`common.v1.BuyFreespin` · `proto/common/v1/buy_freespin.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `active` | `active` | `bool` | implicit |
| 2 | `bet_multiplier` | `betMultiplier` | `int64` | implicit |

## BuyFeatureData

`domain.v1.BuyFeatureData` · `proto/domain/v1/buy_feature.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `name` | `name` | `string` | optional |
| 2 | `unlocked_cells` | `unlockedCells` | `repeated common.v1.OrthogonalPosition` | container |
| 3 | `type` | `type` | `domain.v1.BuyFeatureType` | optional |

## BuyFeatureType

`domain.v1.BuyFeatureType` · `proto/domain/v1/buy_feature.proto`

| Value | Number |
| --- | --- |
| `BUY_FEATURE_TYPE_NO_BUY_UNSPECIFIED` | 0 |
| `BUY_FEATURE_TYPE_STANDARD_BUY` | 1 |
| `BUY_FEATURE_TYPE_SUPER_BUY` | 2 |
| `BUY_FEATURE_TYPE_MYSTERY_BUY` | 3 |
