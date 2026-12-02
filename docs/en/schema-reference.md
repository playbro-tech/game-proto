# Schema reference

Human translation: [Русский](../ru/schema-reference.md).

Complete project-owned descriptor inventory from `.proto`: messages, wire field numbers/types, presence, enums and RPCs. Imported Google types are excluded.

Inventory: 67 messages, 7 enums, 1 service. Messages export a type and `<Name>Schema`; enums export a value and `<Name>Schema`; a service is exported by its own name.

The Field column uses proto names; TypeScript shows the property name or oneof case. `optional` means the explicit keyword; `message presence` means message presence without that keyword; `implicit` means default values without absence tracking. Oneof fields live in a union rather than separate properties.

Semantics: [base API](base-api.md), [GameService](game-service.md), [models](models.md), [gift mode](gift-mode.md). Representations: [serialization](serialization.md). Maintenance: [development](development.md).

## Topics

- [Session commands](schema/session.md)
- [GameService messages and RPCs](schema/game-service.md)
- [GameService steps and symbols](schema/steps.md)
- [Round replay](schema/replay.md)
- [Player and currency](schema/player-and-currency.md)
- [Board, events and payouts](schema/round-data.md)
- [Round state and results](schema/round-state.md)
- [Gifts and bonus rounds](schema/bonuses.md)
- [Modifiers and special mechanics](schema/modifiers.md)

Browse individual names by protobuf namespace below.

## api.base.v1

### [GiftModeRequest](schema/session.md#giftmoderequest)

### [GiftModeResponse](schema/session.md#giftmoderesponse)

### [LoginRequest](schema/session.md#loginrequest)

### [LoginResponse](schema/session.md#loginresponse)

### [PlayRequest](schema/session.md#playrequest)

### [PlayResponse](schema/session.md#playresponse)

### [StartRequest](schema/session.md#startrequest)

### [StartResponse](schema/session.md#startresponse)

### [SyncRequest](schema/session.md#syncrequest)

### [SyncResponse](schema/session.md#syncresponse)

### [ReplayIssuerRequest](schema/replay.md#replayissuerrequest)

### [ReplayIssuerResponse](schema/replay.md#replayissuerresponse)

## api.game.v1

### [GameCommandRequest](schema/game-service.md#gamecommandrequest)

### [GameCommandResponse](schema/game-service.md#gamecommandresponse)

### [GameInitRequest](schema/game-service.md#gameinitrequest)

### [GameInitResponse](schema/game-service.md#gameinitresponse)

## base.v1

### [MaxWinReached](schema/steps.md#maxwinreached)

### [Position](schema/steps.md#position)

### [Step](schema/steps.md#step)

### [SymbolId](schema/steps.md#symbolid)

### [SymbolIdsStep](schema/steps.md#symbolidsstep)

### [SymbolMult](schema/steps.md#symbolmult)

### [SymbolMultipliersStep](schema/steps.md#symbolmultipliersstep)

### [SymbolWin](schema/steps.md#symbolwin)

### [SymbolWinsStep](schema/steps.md#symbolwinsstep)

## common.v1

### [Action](schema/session.md#action)

### [ActionParams](schema/session.md#actionparams)

### [BuyFeature](schema/bonuses.md#buyfeature)

### [BuyFreespin](schema/bonuses.md#buyfreespin)

### [CommandType](schema/session.md#commandtype)

### [CurrencyFormat](schema/player-and-currency.md#currencyformat)

### [CurrencyStyle](schema/player-and-currency.md#currencystyle)

### [CurrencyType](schema/player-and-currency.md#currencytype)

### [Event](schema/round-data.md#event)

### [EventType](schema/round-data.md#eventtype)

### [FeatureModifier](schema/modifiers.md#featuremodifier)

### [GiftSpin](schema/bonuses.md#giftspin)

### [GlobalMultiplier](schema/round-data.md#globalmultiplier)

### [IdList](schema/round-data.md#idlist)

### [Line](schema/round-data.md#line)

### [MaxWin](schema/round-data.md#maxwin)

### [Movement](schema/round-data.md#movement)

### [Multipliers](schema/round-data.md#multipliers)

### [OrthogonalPosition](schema/round-data.md#orthogonalposition)

### [Params](schema/session.md#params)

### [Payouts](schema/round-data.md#payouts)

### [SymbolMultiplier](schema/round-data.md#symbolmultiplier)

### [SymbolPayout](schema/round-data.md#symbolpayout)

### [Trigger](schema/round-data.md#trigger)

### [User](schema/player-and-currency.md#user)

### [ValueList](schema/round-data.md#valuelist)

### [WinData](schema/round-data.md#windata)

### [ReplayRound](schema/replay.md#replayround)

### [PlayReplayRound](schema/replay.md#playreplayround)

### [ReplayRoundProgress](schema/replay.md#replayroundprogress)

## domain.v1

### [AdditionalMultiplier](schema/modifiers.md#additionalmultiplier)

### [Bonus](schema/bonuses.md#bonus)

### [Booster](schema/modifiers.md#booster)

### [BoosterTarget](schema/modifiers.md#boostertarget)

### [BoosterType](schema/modifiers.md#boostertype)

### [BuyFeatureData](schema/bonuses.md#buyfeaturedata)

### [BuyFeatureType](schema/bonuses.md#buyfeaturetype)

### [Cascade](schema/round-state.md#cascade)

### [CollectorVault](schema/modifiers.md#collectorvault)

### [CollectorVaultState](schema/modifiers.md#collectorvaultstate)

### [Context](schema/round-state.md#context)

### [Freespins](schema/bonuses.md#freespins)

### [MoneyBoard](schema/modifiers.md#moneyboard)

### [MoneySymbol](schema/modifiers.md#moneysymbol)

### [RandomEvent](schema/modifiers.md#randomevent)

### [ScreenResult](schema/round-state.md#screenresult)

### [Settings](schema/round-state.md#settings)

### [Spins](schema/round-state.md#spins)

### [SymbolPayoutData](schema/round-state.md#symbolpayoutdata)

## services.v1

### [GameService](schema/game-service.md#gameservice)
