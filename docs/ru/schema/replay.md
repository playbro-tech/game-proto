# Повтор раунда

Канонический источник: [English](../../en/schema/replay.md).

Обозначения полей, типов и наличия значений описаны в [справочнике схем](../schema-reference.md).

Команда повтора указана в [CommandType](session.md#commandtype). Поля `replay` описаны в [LoginRequest](session.md#loginrequest), [LoginResponse](session.md#loginresponse), [PlayRequest](session.md#playrequest) и [PlayResponse](session.md#playresponse).

## ReplayIssuerRequest

`api.base.v1.ReplayIssuerRequest` · `proto/api/base/v1/replay_issuer_request.proto`

| № | Поле | TypeScript | Proto-тип | Presence |
| --- | --- | --- | --- | --- |
| 1 | `command` | `command` | `common.v1.CommandType` | implicit |
| 2 | `request_id` | `requestId` | `string` | implicit |
| 3 | `session_id` | `sessionId` | `string` | implicit |
| 4 | `sign_key` | `signKey` | `string` | implicit |
| 5 | `round_id` | `roundId` | `string` | implicit |

## ReplayIssuerResponse

`api.base.v1.ReplayIssuerResponse` · `proto/api/base/v1/replay_issuer_response.proto`

| № | Поле | TypeScript | Proto-тип | Presence |
| --- | --- | --- | --- | --- |
| 1 | `replay_url` | `replayUrl` | `string` | implicit |

## ReplayRound

`common.v1.ReplayRound` · `proto/common/v1/replay.proto`

| № | Поле | TypeScript | Proto-тип | Presence |
| --- | --- | --- | --- | --- |
| 1 | `round` | `round` | `string` | implicit |

## PlayReplayRound

`common.v1.PlayReplayRound` · `proto/common/v1/replay.proto`

| № | Поле | TypeScript | Proto-тип | Presence |
| --- | --- | --- | --- | --- |
| 1 | `round` | `round` | `string` | implicit |
| 2 | `step` | `step` | `int32` | implicit |

## ReplayRoundProgress

`common.v1.ReplayRoundProgress` · `proto/common/v1/replay.proto`

| № | Поле | TypeScript | Proto-тип | Presence |
| --- | --- | --- | --- | --- |
| 1 | `round` | `round` | `string` | implicit |
| 2 | `step` | `step` | `int32` | implicit |
| 3 | `steps` | `steps` | `int32` | implicit |
| 4 | `finished` | `finished` | `bool` | implicit |
