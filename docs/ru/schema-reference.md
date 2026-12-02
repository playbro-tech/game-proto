# Справочник схем

Канонический источник: [English](../en/schema-reference.md).

Полный перечень дескрипторов проекта из `.proto`: сообщения, wire-номера и типы полей, presence, enum и RPC. Импортированные Google types не включены.

Состав: 67 сообщений, 7 enum, 1 сервис. Для сообщения экспортируются тип и `<Name>Schema`, для enum — значение и `<Name>Schema`; сервис экспортируется под собственным именем.

Колонка «Поле» использует proto-имена, колонка TypeScript — имя свойства или oneof case. `optional` означает явное ключевое слово; `message presence` означает presence сообщения без него; `implicit` — default без различения отсутствия. Oneof-поля находятся в union, а не в отдельных свойствах.

Семантика: [базовый API](base-api.md), [GameService](game-service.md), [модели](models.md), [gift mode](gift-mode.md). Представления: [сериализация](serialization.md). Обновление: [разработка](development.md).

## Темы

- [Команды сессии](schema/session.md)
- [Сообщения и RPC GameService](schema/game-service.md)
- [Шаги и символы GameService](schema/steps.md)
- [Повтор раунда](schema/replay.md)
- [Игрок и валюта](schema/player-and-currency.md)
- [Поле, события и выплаты](schema/round-data.md)
- [Состояние и результаты раунда](schema/round-state.md)
- [Гифты и бонусные раунды](schema/bonuses.md)
- [Модификаторы и особые механики](schema/modifiers.md)

Названия ниже сгруппированы по пространствам имён protobuf.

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
