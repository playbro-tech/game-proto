# Session commands

Human translation: [Русский](../../ru/schema/session.md).

Fields, types and presence conventions are described in the [schema reference](../schema-reference.md).

## GiftModeRequest

`api.base.v1.GiftModeRequest` · `proto/api/base/v1/gift_mode_request.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `command` | `command` | `common.v1.CommandType` | implicit |
| 2 | `session_id` | `sessionId` | `string` | implicit |
| 3 | `sign_key` | `signKey` | `string` | implicit |
| 4 | `paused` | `paused` | `bool` | optional |

## GiftModeResponse

`api.base.v1.GiftModeResponse` · `proto/api/base/v1/gift_mode_response.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `gift_spin` | `giftSpin` | `common.v1.GiftSpin` | message presence |

## LoginRequest

`api.base.v1.LoginRequest` · `proto/api/base/v1/login_request.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `command` | `command` | `common.v1.CommandType` | implicit |
| 2 | `game_name` | `gameName` | `string` | implicit |
| 3 | `token` | `token` | `string` | implicit |
| 4 | `language` | `language` | `string` | implicit |
| 5 | `replay` | `replay` | `common.v1.ReplayRound` | optional |

## LoginResponse

`api.base.v1.LoginResponse` · `proto/api/base/v1/login_response.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `user` | `user` | `common.v1.User` | message presence |
| 2 | `sign_key` | `signKey` | `string` | implicit |
| 3 | `gift_spin` | `giftSpin` | `common.v1.GiftSpin` | message presence |
| 4 | `replay` | `replay` | `common.v1.ReplayRoundProgress` | optional |

## PlayRequest

`api.base.v1.PlayRequest` · `proto/api/base/v1/play_request.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `command` | `command` | `common.v1.CommandType` | implicit |
| 2 | `action` | `action` | `common.v1.Action` | message presence |
| 3 | `session_id` | `sessionId` | `string` | implicit |
| 4 | `sign_key` | `signKey` | `string` | implicit |
| 5 | `gift_spin` | `giftSpin` | `bool` | implicit |
| 6 | `quick_spin` | `quickSpin` | `bool` | implicit |
| 7 | `set_denominator` | `setDenominator` | `int32` | implicit |
| 8 | `replay` | `replay` | `common.v1.PlayReplayRound` | optional |

## PlayResponse

`api.base.v1.PlayResponse` · `proto/api/base/v1/play_response.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `user` | `user` | `common.v1.User` | message presence |
| 2 | `context` | `context` | `domain.v1.Context` | message presence |
| 3 | `replay` | `replay` | `common.v1.ReplayRoundProgress` | optional |

## StartRequest

`api.base.v1.StartRequest` · `proto/api/base/v1/start_request.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `command` | `command` | `common.v1.CommandType` | implicit |
| 2 | `game_name` | `gameName` | `string` | implicit |
| 3 | `session_id` | `sessionId` | `string` | implicit |
| 4 | `sign_key` | `signKey` | `string` | implicit |
| 5 | `mode` | `mode` | `string` | optional |

## StartResponse

`api.base.v1.StartResponse` · `proto/api/base/v1/start_response.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `user` | `user` | `common.v1.User` | message presence |
| 2 | `context` | `context` | `domain.v1.Context` | message presence |
| 3 | `settings` | `settings` | `domain.v1.Settings` | message presence |

## SyncRequest

`api.base.v1.SyncRequest` · `proto/api/base/v1/sync_request.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `command` | `command` | `common.v1.CommandType` | implicit |
| 2 | `session_id` | `sessionId` | `string` | implicit |
| 3 | `sign_key` | `signKey` | `string` | implicit |

## SyncResponse

`api.base.v1.SyncResponse` · `proto/api/base/v1/sync_response.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `user` | `user` | `common.v1.User` | message presence |
| 2 | `gift_spin` | `giftSpin` | `common.v1.GiftSpin` | message presence |

## Action

`common.v1.Action` · `proto/common/v1/action.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `name` | `name` | `string` | implicit |
| 2 | `params` | `params` | `common.v1.ActionParams` | message presence |

## ActionParams

`common.v1.ActionParams` · `proto/common/v1/action.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `bet_per_line` | `betPerLine` | `int32` | optional |
| 2 | `lines` | `lines` | `int32` | optional |
| 3 | `feature_id` | `featureId` | `int32` | optional |
| 4 | `user_choose` | `userChoose` | `int32` | optional |
| 5 | `ante_bet` | `anteBet` | `string` | optional |
| 6 | `cheat` | `cheat` | `string` | optional |

## CommandType

`common.v1.CommandType` · `proto/common/v1/command_type.proto`

| Value | Number |
| --- | --- |
| `COMMAND_TYPE_UNKNOWN_UNSPECIFIED` | 0 |
| `sync` | 1 |
| `login` | 2 |
| `start` | 3 |
| `play` | 4 |
| `ready` | 5 |
| `gift_mode` | 6 |
| `replay_link` | 7 |

## Params

`common.v1.Params` · `proto/common/v1/buy_feature.proto`

| Tag | Field | TypeScript | Proto type | Presence |
| --- | --- | --- | --- | --- |
| 1 | `choice` | `choice` | `repeated int64` | container |
