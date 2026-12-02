# Игрок и валюта

Канонический источник: [English](../../en/schema/player-and-currency.md).

Обозначения полей, типов и наличия значений описаны в [справочнике схем](../schema-reference.md).

## User

`common.v1.User` · `proto/common/v1/user.proto`

| № | Поле | TypeScript | Proto-тип | Presence |
| --- | --- | --- | --- | --- |
| 1 | `balance` | `balance` | `int64` | implicit |
| 2 | `currency_code` | `currencyCode` | `string` | implicit |
| 3 | `currency` | `currency` | `string` | implicit |

## CurrencyFormat

`common.v1.CurrencyFormat` · `proto/common/v1/currency.proto`

| № | Поле | TypeScript | Proto-тип | Presence |
| --- | --- | --- | --- | --- |
| 1 | `currency_style` | `currencyStyle` | `string` | implicit |
| 2 | `style` | `style` | `string` | implicit |
| 3 | `bet_multiplier_exponent` | `betMultiplierExponent` | `int32` | implicit |

## CurrencyStyle

`common.v1.CurrencyStyle` · `proto/common/v1/currency.proto`

| Значение | Номер |
| --- | --- |
| `CURRENCY_STYLE_UNKNOWN_UNSPECIFIED` | 0 |
| `CURRENCY_STYLE_MONEY` | 1 |
| `CURRENCY_STYLE_FUN` | 2 |
| `CURRENCY_STYLE_CRYPTO` | 3 |

## CurrencyType

`common.v1.CurrencyType` · `proto/common/v1/currency.proto`

| Значение | Номер |
| --- | --- |
| `CURRENCY_TYPE_UNKNOWN_UNSPECIFIED` | 0 |
| `CURRENCY_TYPE_SYMBOL` | 1 |
| `CURRENCY_TYPE_CODE` | 2 |
| `CURRENCY_TYPE_HIDDEN` | 3 |
