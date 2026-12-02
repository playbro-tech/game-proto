# Modifiers and special mechanics

Human translation: [Русский](../../ru/schema/modifiers.md).

Fields, types and presence conventions are described in the [schema reference](../schema-reference.md).

## FeatureModifier

`common.v1.FeatureModifier` · `proto/common/v1/feature_modifier.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `type` | `type` | `string` | implicit |
| 2 | `value` | `value` | `int64` | optional |
| 3 | `target_type` | `targetType` | `string` | optional |
| 4 | `symbols` | `symbols` | `repeated uint32` | container |
| 5 | `positions` | `positions` | `repeated common.v1.OrthogonalPosition` | container |

## AdditionalMultiplier

`domain.v1.AdditionalMultiplier` · `proto/domain/v1/hold_and_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `trigger` | `trigger` | `string` | implicit |
| 2 | `value` | `value` | `int64` | implicit |
| 3 | `positions` | `positions` | `repeated common.v1.OrthogonalPosition` | container |

## Booster

`domain.v1.Booster` · `proto/domain/v1/hold_and_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `type` | `type` | `domain.v1.BoosterType` | implicit |
| 2 | `value` | `value` | `int64` | implicit |
| 3 | `targets` | `targets` | `repeated domain.v1.BoosterTarget` | container |

## BoosterTarget

`domain.v1.BoosterTarget` · `proto/domain/v1/hold_and_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `position` | `position` | `common.v1.OrthogonalPosition` | message presence |
| 2 | `value` | `value` | `int64` | implicit |

## BoosterType

`domain.v1.BoosterType` · `proto/domain/v1/hold_and_win.proto`

| Value | Number |
| --- | --- |
| `BOOSTER_TYPE_UNKNOWN_UNSPECIFIED` | 0 |
| `BOOSTER_TYPE_BOOST` | 1 |
| `BOOSTER_TYPE_SPAWN` | 2 |
| `BOOSTER_TYPE_REROLL` | 3 |

## CollectorVault

`domain.v1.CollectorVault` · `proto/domain/v1/hold_and_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `total_money` | `totalMoney` | `int64` | implicit |

## CollectorVaultState

`domain.v1.CollectorVaultState` · `proto/domain/v1/collector_vault.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `state` | `state` | `int64` | implicit |
| 2 | `from` | `from` | `int64` | implicit |
| 3 | `to` | `to` | `int64` | implicit |

## MoneyBoard

`domain.v1.MoneyBoard` · `proto/domain/v1/hold_and_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `moneys` | `moneys` | `repeated common.v1.ValueList` | container |
| 2 | `moneys_multipliers` | `moneysMultipliers` | `repeated common.v1.IdList` | container |
| 3 | `new_moneys` | `newMoneys` | `repeated domain.v1.MoneySymbol` | container |
| 4 | `round_left` | `roundLeft` | `int64` | implicit |
| 5 | `total_win` | `totalWin` | `int64` | implicit |

## MoneySymbol

`domain.v1.MoneySymbol` · `proto/domain/v1/hold_and_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `position` | `position` | `common.v1.OrthogonalPosition` | message presence |
| 2 | `value` | `value` | `int64` | implicit |

## RandomEvent

`domain.v1.RandomEvent` · `proto/domain/v1/hold_and_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `triggered` | `triggered` | `string` | implicit |
| 2 | `positions` | `positions` | `repeated common.v1.OrthogonalPosition` | container |
