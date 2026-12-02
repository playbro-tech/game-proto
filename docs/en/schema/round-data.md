# Board, events and payouts

Human translation: [Русский](../../ru/schema/round-data.md).

Fields, types and presence conventions are described in the [schema reference](../schema-reference.md).

## Event

`common.v1.Event` · `proto/common/v1/event.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `type` | `type` | `common.v1.EventType` | implicit |
| 2 | `value` | `value` | `int32` | optional |
| 3 | `unlocked_cells` | `unlockedCells` | `repeated common.v1.OrthogonalPosition` | container |
| 4 | `updated_positions` | `updatedPositions` | `repeated common.v1.OrthogonalPosition` | container |
| 5 | `name` | `name` | `string` | optional |
| 6 | `target_type` | `targetType` | `string` | optional |
| 7 | `symbols` | `symbols` | `repeated uint32` | container |

## EventType

`common.v1.EventType` · `proto/common/v1/event.proto`

| Value | Number |
| --- | --- |
| `EVENT_TYPE_UNKNOWN_UNSPECIFIED` | 0 |
| `EVENT_TYPE_GLOBAL_MULTIPLIER_UPDATE` | 1 |
| `EVENT_TYPE_BOOM` | 2 |
| `EVENT_TYPE_SELECTION` | 3 |
| `EVENT_TYPE_LINE` | 4 |
| `EVENT_TYPE_TRANSITION` | 5 |
| `EVENT_TYPE_ANTICIPATION` | 6 |
| `EVENT_TYPE_RANDOM_MULTIPLIER` | 7 |

## GlobalMultiplier

`common.v1.GlobalMultiplier` · `proto/common/v1/multiplier.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `value` | `value` | `int64` | implicit |
| 2 | `trigger` | `trigger` | `common.v1.Trigger` | optional |

## IdList

`common.v1.IdList` · `proto/common/v1/id_list.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `ids` | `ids` | `repeated uint32` | container |

## Line

`common.v1.Line` · `proto/common/v1/line.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `number` | `number` | `int32` | implicit |
| 2 | `positions` | `positions` | `repeated common.v1.OrthogonalPosition` | container |

## MaxWin

`common.v1.MaxWin` · `proto/common/v1/max_win.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `value` | `value` | `uint32` | implicit |
| 2 | `cut` | `cut` | `bool` | optional |

## Movement

`common.v1.Movement` · `proto/common/v1/movement.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `from_x` | `fromX` | `int32` | implicit |
| 2 | `from_y` | `fromY` | `int32` | implicit |
| 3 | `to_x` | `toX` | `int32` | implicit |
| 4 | `to_y` | `toY` | `int32` | implicit |

## Multipliers

`common.v1.Multipliers` · `proto/common/v1/multiplier.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `placement` | `placement` | `repeated common.v1.SymbolMultiplier` | container |
| 2 | `matrix_placement` | `matrixPlacement` | `repeated common.v1.IdList` | container |
| 3 | `total_multiplier` | `totalMultiplier` | `int64` | implicit |

## OrthogonalPosition

`common.v1.OrthogonalPosition` · `proto/common/v1/orthogonal_position.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `x` | `x` | `int32` | implicit |
| 2 | `y` | `y` | `int32` | implicit |

## Payouts

`common.v1.Payouts` · `proto/common/v1/payouts.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `values` | `values` | `repeated int32` | container |

## SymbolMultiplier

`common.v1.SymbolMultiplier` · `proto/common/v1/multiplier.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `position` | `position` | `common.v1.OrthogonalPosition` | message presence |
| 2 | `value` | `value` | `int64` | implicit |
| 3 | `trigger` | `trigger` | `common.v1.Trigger` | optional |

## SymbolPayout

`common.v1.SymbolPayout` · `proto/common/v1/symbol_payout.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `type` | `type` | `string` | implicit |
| 2 | `multiplier` | `multiplier` | `double` | implicit |
| 4 | `freespins` | `freespins` | `int32` | optional |
| 5 | `trigger` | `trigger` | `string` | optional |

## Trigger

`common.v1.Trigger` · `proto/common/v1/trigger.proto`

| Value | Number |
| --- | --- |
| `UNKNOWN_UNSPECIFIED` | 0 |
| `FREESPINS` | 1 |
| `RETRIGGER_FREESPINS` | 2 |
| `MAXWIN` | 3 |
| `BONUS` | 4 |

## ValueList

`common.v1.ValueList` · `proto/common/v1/value_list.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `values` | `values` | `repeated int64` | container |

## WinData

`common.v1.WinData` · `proto/common/v1/windata.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `symbol` | `symbol` | `uint32` | implicit |
| 2 | `amount` | `amount` | `int64` | implicit |
| 3 | `positions` | `positions` | `repeated common.v1.OrthogonalPosition` | container |
| 4 | `line` | `line` | `int32` | optional |
| 5 | `trigger` | `trigger` | `common.v1.Trigger` | optional |
| 6 | `freespins` | `freespins` | `int32` | optional |
