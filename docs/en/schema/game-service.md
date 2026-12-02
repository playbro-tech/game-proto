# GameService messages and RPCs

Human translation: [Русский](../../ru/schema/game-service.md).

Fields, types and presence conventions are described in the [schema reference](../schema-reference.md).

## GameCommandRequest

`api.game.v1.GameCommandRequest` · `proto/api/game/v1/game_command.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `command` | `command` | `string` | implicit |
| 2 | `payload` | `payload` | `google.protobuf.Struct` | message presence |

## GameCommandResponse

`api.game.v1.GameCommandResponse` · `proto/api/game/v1/game_command.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `balance` | `balance` | `uint32` | implicit |
| 2 | `steps` | `steps` | `repeated base.v1.Step` | container |

## GameInitRequest

`api.game.v1.GameInitRequest` · `proto/api/game/v1/game_init.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `game_name` | `gameName` | `string` | implicit |

## GameInitResponse

`api.game.v1.GameInitResponse` · `proto/api/game/v1/game_init.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `balance` | `balance` | `int32` | implicit |
| 2 | `currency_code` | `currencyCode` | `string` | implicit |
| 3 | `bets` | `bets` | `repeated int32` | container |
| 4 | `lines` | `lines` | `repeated common.v1.Line` | container |
| 5 | `symbol_payouts` | `symbolPayouts` | `map<int32, common.v1.Payouts>` | container |
| 6 | `scatter_payouts` | `scatterPayouts` | `map<int32, common.v1.Payouts>` | container |
| 7 | `steps` | `steps` | `repeated base.v1.Step` | container |

## GameService

`services.v1.GameService` · `proto/services/v1/game_service.proto`

| RPC | Request | Response |
| --- | --- | --- |
| `GameInit` | `api.game.v1.GameInitRequest` | `api.game.v1.GameInitResponse` |
| `GameCommand` | `api.game.v1.GameCommandRequest` | `api.game.v1.GameCommandResponse` |
