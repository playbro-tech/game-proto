# Round state and results

Human translation: [Русский](../../ru/schema/round-state.md).

Fields, types and presence conventions are described in the [schema reference](../schema-reference.md).

## Cascade

`domain.v1.Cascade` · `proto/domain/v1/cascade.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `reels` | `reels` | `repeated common.v1.IdList` | container |
| 2 | `clusters` | `clusters` | `repeated common.v1.WinData` | container |
| 3 | `unlocked_cells` | `unlockedCells` | `repeated common.v1.OrthogonalPosition` | container |
| 4 | `blocked_cells` | `blockedCells` | `repeated common.v1.OrthogonalPosition` | container |
| 5 | `moved_blocked_cells` | `movedBlockedCells` | `repeated common.v1.Movement` | container |
| 6 | `events` | `events` | `repeated common.v1.Event` | container |
| 7 | `scatters` | `scatters` | `repeated common.v1.WinData` | container |

## Context

`domain.v1.Context` · `proto/domain/v1/context.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `actions` | `actions` | `repeated string` | container |
| 2 | `current` | `current` | `string` | implicit |
| 3 | `gift_spin` | `giftSpin` | `common.v1.GiftSpin` | message presence |
| 4 | `spins` | `spins` | `domain.v1.Spins` | message presence |
| 5 | `freespins` | `freespins` | `domain.v1.Freespins` | message presence |
| 6 | `buy_feature_data` | `buyFeatureData` | `domain.v1.BuyFeatureData` | optional |
| 7 | `bonus` | `bonus` | `domain.v1.Bonus` | message presence |

## ScreenResult

`domain.v1.ScreenResult` · `proto/domain/v1/screen_result.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `reels` | `reels` | `repeated common.v1.IdList` | container |
| 2 | `symbol_win` | `symbolWin` | `repeated common.v1.WinData` | container |
| 3 | `scatters` | `scatters` | `repeated common.v1.WinData` | container |

## Settings

`domain.v1.Settings` · `proto/domain/v1/settings.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `bet_per_spin` | `betPerSpin` | `int64` | implicit |
| 2 | `bet_factor` | `betFactor` | `repeated int64` | container |
| 3 | `bets` | `bets` | `repeated int64` | container |
| 4 | `currency_format` | `currencyFormat` | `common.v1.CurrencyFormat` | message presence |
| 5 | `paytable` | `paytable` | `google.protobuf.Struct` | message presence |
| 6 | `buy_freespin` | `buyFreespin` | `common.v1.BuyFreespin` | optional |
| 7 | `buy_features` | `buyFeatures` | `repeated common.v1.BuyFeature` | container |
| 8 | `collector_vault` | `collectorVault` | `repeated domain.v1.CollectorVaultState` | container |

## Spins

`domain.v1.Spins` · `proto/domain/v1/spins.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `round_bet` | `roundBet` | `int64` | implicit |
| 2 | `round_win` | `roundWin` | `int64` | implicit |
| 3 | `winline` | `winline` | `repeated common.v1.WinData` | container |
| 4 | `screen_result` | `screenResult` | `domain.v1.ScreenResult` | optional |
| 5 | `cascade` | `cascade` | `repeated domain.v1.Cascade` | container |
| 6 | `multipliers` | `multipliers` | `common.v1.Multipliers` | optional |
| 7 | `global_multiplier` | `globalMultiplier` | `common.v1.GlobalMultiplier` | optional |
| 8 | `bet_per_line` | `betPerLine` | `int64` | optional |
| 9 | `max_win` | `maxWin` | `common.v1.MaxWin` | optional |
| 10 | `moneys_values` | `moneysValues` | `repeated common.v1.ValueList` | container |
| 11 | `moneys_multipliers` | `moneysMultipliers` | `repeated common.v1.IdList` | container |
| 12 | `collector_vault` | `collectorVault` | `domain.v1.CollectorVault` | optional |
| 13 | `random_event` | `randomEvent` | `domain.v1.RandomEvent` | optional |
| 14 | `events` | `events` | `repeated common.v1.Event` | container |

## SymbolPayoutData

`domain.v1.SymbolPayoutData` · `proto/domain/v1/settings.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `payouts` | `payouts` | `repeated common.v1.SymbolPayout` | container |
