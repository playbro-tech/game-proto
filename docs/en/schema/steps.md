# GameService steps and symbols

Human translation: [Русский](../../ru/schema/steps.md).

Fields, types and presence conventions are described in the [schema reference](../schema-reference.md).

## MaxWinReached

`base.v1.MaxWinReached` · `proto/base/v1/max_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `max_win_value` | `maxWinValue` | `uint32` | implicit |
| 2 | `cut` | `cut` | `bool` | optional |

## Position

`base.v1.Position` · `proto/base/v1/position.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `x` | `x` | `int32` | implicit |
| 2 | `y` | `y` | `int32` | implicit |

## Step

`base.v1.Step` · `proto/base/v1/step.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `symbol_ids` | `symbolIds` | `base.v1.SymbolIdsStep` | oneof payload |
| 2 | `symbol_wins` | `symbolWins` | `base.v1.SymbolWinsStep` | oneof payload |
| 3 | `symbol_multipliers` | `symbolMultipliers` | `base.v1.SymbolMultipliersStep` | oneof payload |
| 4 | `max_win_reached` | `maxWinReached` | `base.v1.MaxWinReached` | oneof payload |

## SymbolId

`base.v1.SymbolId` · `proto/base/v1/symbol_id.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `id` | `id` | `uint32` | implicit |
| 2 | `position` | `position` | `base.v1.Position` | message presence |

## SymbolIdsStep

`base.v1.SymbolIdsStep` · `proto/base/v1/step.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `items` | `items` | `repeated base.v1.SymbolId` | container |

## SymbolMult

`base.v1.SymbolMult` · `proto/base/v1/symbol_multiplier.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `multiplier` | `multiplier` | `uint32` | implicit |
| 2 | `position` | `position` | `base.v1.Position` | message presence |

## SymbolMultipliersStep

`base.v1.SymbolMultipliersStep` · `proto/base/v1/step.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `items` | `items` | `repeated base.v1.SymbolMult` | container |

## SymbolWin

`base.v1.SymbolWin` · `proto/base/v1/symbol_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `win` | `win` | `uint32` | implicit |
| 2 | `positions` | `positions` | `repeated base.v1.Position` | container |

## SymbolWinsStep

`base.v1.SymbolWinsStep` · `proto/base/v1/step.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `items` | `items` | `repeated base.v1.SymbolWin` | container |
