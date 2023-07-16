# Supported Exchanges/Brokers

## Special Considerations

Exchanges that do not have a TestNet should be considwered higher risk. These exchanges function only on *real* money with no way to validate your trading approach safely. Please use extreme care.

Exchanges that do **NOT** have a public API **WIL** have IP filtering and are all but guarenteed to have some from of KYC (know your customer) verification. Even with a public API, many exchanges use IP filtering.

## Forex Brokers
### Confirmed working brokers

   1. oanda (via demo and live account)

## Cryptocurrency Exchanges
### Confirmed working exchanges

   1. binance (via testnet)
   1. binanceusdm (via testnet)
   1. ftx (via users)
   1. ftxus (via live trading)
   1. kraken (spot market via live trading)
   1. kucoin (via live trading)
   1. kucoinfutures (via live trading)
   1. Phemex (via testnet)

### Theoretically supported

This is a theoretical list. The exchange name listed below is what MUST be used in your alert message to interact with a given exchange. Some exchanges may NOT work, but I have no way of testing them due to legal or juristional limitations/requirements. Fields with a **Y** in them are **REQUIRED** by the exchange for login credentials.

For example, Kucoin and BitGet requires a password (PassPhrase), so the following MUST be in your exchange config file:

```json
"Passphrase":"blah",
```

BitMart requires an **UserID**:

```json
"UserID":"blah",
```

The column name **IS** the Jackrabbit Relay configuration element reference and it is **CASE SENSITIVE**. Be aware that this table scrolls left/right.

Market type should be used on every exchange appropriate to the MarketType column and the market you are trading. For example for market that supports futures:

```json
"MarketType":"future",
```

Not all market types support trading. Some market types are for exchange usage only. Please consult your exchange API documentation for proper trading market types. The exchange/config ID column is the references used as the configuration file name, for example, the Binance futures market configuration file is `binanceusdm.cfg`.

| Exchange | Public<br>API| TestNet | Order types | Market type | API | SECRET | UserID | UserLogin | Passphrase | 2Factor | PrivateKey | LoginWallet | Token |
|:--|:-:|:-:|:--|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| ace                  | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| alpaca               | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| ascendex             | Y | Y | Limit<br>Market  | spot<br>swap<br>future<br>margin | Y | Y | - | - | - | - | - | - | - |
| bequant              | Y | Y | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| bigone               | Y | - | Limit<br>Market  | spot<br>funding<br>future<br>swap | Y | Y | - | - | - | - | - | - | - |
| binance              | - | Y | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - |
| binancecoinm         | - | Y | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - |
| binanceus            | Y | Y | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - |
| binanceusdm          | - | Y | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - |
| bit2c                | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbank              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbay               | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbns               | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitcoincom           | Y | Y | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| bitfinex             | Y | - | Limit<br>Market  | spot<br>margin<br>funding<br>swap | Y | Y | - | - | - | - | - | - | - |
| bitfinex2            | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitflyer             | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitforex             | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitget               | Y | - | Limit<br>ONLY    | main<br>spot<br>future<br>contract<br>mix | Y | Y | - | - | Y | - | - | - | - |
| bithumb              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitmart              | Y | - | Limit<br>ONLY    | spot | Y | Y | Y | - | - | - | - | - | - |
| bitmex               | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitopro              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitpanda             | Y | - | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - |
| bitrue               | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitso                | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitstamp             | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitstamp1            | Y | - | Limit<br>Market  | spot | Y | Y | Y | - | - | - | - | - | - |
| bittrex              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitvavo              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bkex                 | Y | - | Limit<br>Market  | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| bl3p                 | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| blockchaincom        | Y | Y | Limit<br>Market  | spot | - | Y | - | - | - | - | - | - | - |
| btcalpha             | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcbox               | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcmarkets           | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btctradeua           | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcturk              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bybit                | - | Y | Limit<br>ONLY    | spot<br>margin<br>future<br>swap<br>option<br>investment<br>unified<br>funding<br>fund<br>contract | Y | Y | - | - | - | - | - | - | - |
| cex                  | Y | - | Limit<br>ONLY    | spot | Y | Y | Y | - | - | - | - | - | - |
| coinbase             | - | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| coinbaseprime        | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | Y | - | - | - | - |
| coinbasepro          | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | Y | - | - | - | - |
| coincheck            | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinex               | Y | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| coinfalcon           | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinmate             | Y | - | Limit<br>Market  | spot | Y | Y | Y | - | - | - | - | - | - |
| coinone              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinsph              | Y | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| coinspot             | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| cryptocom            | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| currencycom          | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| delta                | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| deribit              | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| digifinex            | Y | - | Limit<br>Market  | spot<br>margin<br>OTC | Y | Y | - | - | - | - | - | - | - |
| exmo                 | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| fmfwio               | Y | Y | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| gate                 | Y | Y | Limit<br>Market  | funding<br>spot<br>margin<br>cross_margin<br>cross<br>isolated<br>swap<br>future<br>futures<br>delivery<br>option<br>options | Y | Y | - | - | - | - | - | - | - |
| gateio               | Y | Y | Limit<br>Market  | funding<br>spot<br>margin<br>cross_margin<br>cross<br>isolated<br>swap<br>future<br>futures<br>delivery<br>option<br>options | Y | Y | - | - | - | - | - | - | - |
| gemini               | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| hitbtc               | Y | Y | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| hitbtc3              | Y | Y | Limit<br>Market  | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| hollaex              | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| huobi                | Y | - | Limit<br>ONLY    | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| huobijp              | Y | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| huobipro             | Y | - | Limit<br>ONLY    | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| idex                 | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | Y | Y | - |
| independentreserve   | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| indodax              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| kraken               | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| krakenfutures        | Y | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| kucoin               | Y | Y | Limit<br>Market  | spot<br>margin<br>cross<br>isolated<br>main<br>funding<br>future<br>swap<br>mining<br>hf | Y | Y | - | - | Y | - | - | - | - |
| kucoinfutures        | Y | Y | Limit<br>Market  | spot<br>margin<br>cross<br>isolated<br>main<br>funding<br>future<br>swap<br>mining<br>hf | Y | Y | - | - | Y | - | - | - | - |
| kuna                 | - | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| latoken              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lbank                | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lbank2               | Y | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| luno                 | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lykke                | Y | - | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - |
| mercado              | - | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| mexc                 | Y | - | Limit<br>ONLY    | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| mexc3                | Y | - | Limit<br>ONLY    | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| ndax                 | Y | Y | Limit<br>Market  | spot | Y | Y | Y | Y | Y | - | - | - | - |
| novadax              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| oceanex              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| okcoin               | - | Y | Limit<br>ONLY    | spot<br>funding<br>main | Y | Y | - | - | Y | - | - | - | - |
| okex                 | Y | Y | Limit<br>ONLY    | funding<br>trading<br>spot<br>future<br>futures<br>margin<br>swap<br>option | Y | Y | - | - | Y | - | - | - | - |
| okex5                | Y | Y | Limit<br>ONLY    | funding<br>trading<br>spot<br>future<br>futures<br>margin<br>swap<br>option | Y | Y | - | - | Y | - | - | - | - |
| okx                  | Y | Y | Limit<br>ONLY    | funding<br>trading<br>spot<br>future<br>futures<br>margin<br>swap<br>option | Y | Y | - | - | Y | - | - | - | - |
| paymium              | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| phemex               | Y | Y | Limit<br>Market  | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| poloniex             | Y | Y | Limit<br>Market  | spot<br>future | Y | Y | - | - | - | - | - | - | - |
| poloniexfutures      | Y | - | Limit<br>Market  | spot | Y | Y | - | - | Y | - | - | - | - |
| probit               | Y | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| tidex                | - | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| timex                | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| tokocrypto           | - | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| upbit                | Y | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| wavesexchange        | Y | Y | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| wazirx               | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| whitebit             | Y | - | Limit<br>Market  | main<br>spot<br>margin<br>trade | Y | Y | - | - | - | - | - | - | - |
| woo                  | Y | Y | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| yobit                | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| zaif                 | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| zonda                | Y | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |