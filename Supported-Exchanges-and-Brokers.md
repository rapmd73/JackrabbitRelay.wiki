# Supported Exchanges/Brokers

## Forex Brokers
### Confirmed working brokers

   1. oanda (via demo account)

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

Market type should be used on every exchange appropriate to the MarketType column and the market you are trading. For example for  market that supports futures:

```json
"MarketType":"future",
```

Not all market types support trading. Some market types are for exchange usage only. Please consult your exchange API documentation for proper trading market types. The exchange/config ID column is the references used as the configuration file name, for example, the Binance futures market configuration file is `binanceusdm.cfg`.

| Exchange | TestNet | Order types | Market type | API | SECRET | UserID | UserLogin | Passphrase | 2Factor | PrivateKey | LoginWallet | Token |
|:--|:-:|:--|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| ace                  | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| alpaca               | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| ascendex             | Y | Limit<br>Market  | spot<br>swap<br>future<br>margin | Y | Y | - | - | - | - | - | - | - |
| bequant              | Y | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| bigone               | - | Limit<br>Market  | spot<br>funding<br>future<br>swap | Y | Y | - | - | - | - | - | - | - |
| binance              | Y | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - |
| binancecoinm         | Y | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - |
| binanceus            | Y | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - |
| binanceusdm          | Y | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - |
| bit2c                | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbank              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbay               | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbns               | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitcoincom           | Y | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| bitfinex             | - | Limit<br>Market  | spot<br>margin<br>funding<br>swap | Y | Y | - | - | - | - | - | - | - |
| bitfinex2            | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitflyer             | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitforex             | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitget               | - | Limit<br>ONLY    | main<br>spot<br>future<br>contract<br>mix | Y | Y | - | - | Y | - | - | - | - |
| bithumb              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitmart              | - | Limit<br>ONLY    | spot | Y | Y | Y | - | - | - | - | - | - |
| bitmex               | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitopro              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitpanda             | - | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - |
| bitrue               | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitso                | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitstamp             | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitstamp1            | - | Limit<br>Market  | spot | Y | Y | Y | - | - | - | - | - | - |
| bittrex              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitvavo              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bkex                 | - | Limit<br>Market  | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| bl3p                 | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| blockchaincom        | Y | Limit<br>Market  | spot | - | Y | - | - | - | - | - | - | - |
| btcalpha             | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcbox               | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcex                | - | Limit<br>ONLY    | wallet<br>spot<br>perpetual<br>margin<br>swap<br>BTC<br>ETH | Y | Y | - | - | - | - | - | - | - |
| btcmarkets           | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btctradeua           | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcturk              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bybit                | Y | Limit<br>ONLY    | spot<br>margin<br>future<br>swap<br>option<br>investment<br>unified<br>funding<br>fund<br>contract | Y | Y | - | - | - | - | - | - | - |
| cex                  | - | Limit<br>ONLY    | spot | Y | Y | Y | - | - | - | - | - | - |
| coinbase             | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| coinbaseprime        | Y | Limit<br>Market  | spot | Y | Y | - | - | Y | - | - | - | - |
| coinbasepro          | Y | Limit<br>Market  | spot | Y | Y | - | - | Y | - | - | - | - |
| coincheck            | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinex               | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| coinfalcon           | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinmate             | - | Limit<br>Market  | spot | Y | Y | Y | - | - | - | - | - | - |
| coinone              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinsph              | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| coinspot             | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| cryptocom            | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| currencycom          | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| delta                | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| deribit              | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| digifinex            | - | Limit<br>Market  | spot<br>margin<br>OTC | Y | Y | - | - | - | - | - | - | - |
| exmo                 | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| fmfwio               | Y | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| gate                 | Y | Limit<br>Market  | funding<br>spot<br>margin<br>cross_margin<br>cross<br>isolated<br>swap<br>future<br>futures<br>delivery<br>option<br>options | Y | Y | - | - | - | - | - | - | - |
| gateio               | Y | Limit<br>Market  | funding<br>spot<br>margin<br>cross_margin<br>cross<br>isolated<br>swap<br>future<br>futures<br>delivery<br>option<br>options | Y | Y | - | - | - | - | - | - | - |
| gemini               | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| hitbtc               | Y | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| hitbtc3              | Y | Limit<br>Market  | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| hollaex              | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| huobi                | - | Limit<br>ONLY    | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| huobijp              | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| huobipro             | - | Limit<br>ONLY    | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| idex                 | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | Y | Y | - |
| independentreserve   | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| indodax              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| kraken               | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| krakenfutures        | Y | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| kucoin               | Y | Limit<br>Market  | spot<br>margin<br>cross<br>isolated<br>main<br>funding<br>future<br>swap<br>mining<br>hf | Y | Y | - | - | Y | - | - | - | - |
| kucoinfutures        | Y | Limit<br>Market  | spot<br>margin<br>cross<br>isolated<br>main<br>funding<br>future<br>swap<br>mining<br>hf | Y | Y | - | - | Y | - | - | - | - |
| kuna                 | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| latoken              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lbank                | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lbank2               | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| luno                 | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lykke                | - | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - |
| mercado              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| mexc                 | - | Limit<br>ONLY    | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| mexc3                | - | Limit<br>ONLY    | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| ndax                 | Y | Limit<br>Market  | spot | Y | Y | Y | Y | Y | - | - | - | - |
| novadax              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| oceanex              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| okcoin               | Y | Limit<br>ONLY    | spot<br>funding<br>main | Y | Y | - | - | Y | - | - | - | - |
| okex                 | Y | Limit<br>ONLY    | funding<br>trading<br>spot<br>future<br>futures<br>margin<br>swap<br>option | Y | Y | - | - | Y | - | - | - | - |
| okex5                | Y | Limit<br>ONLY    | funding<br>trading<br>spot<br>future<br>futures<br>margin<br>swap<br>option | Y | Y | - | - | Y | - | - | - | - |
| okx                  | Y | Limit<br>ONLY    | funding<br>trading<br>spot<br>future<br>futures<br>margin<br>swap<br>option | Y | Y | - | - | Y | - | - | - | - |
| paymium              | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| phemex               | Y | Limit<br>Market  | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| poloniex             | Y | Limit<br>Market  | spot<br>future | Y | Y | - | - | - | - | - | - | - |
| poloniexfutures      | - | Limit<br>Market  | spot | Y | Y | - | - | Y | - | - | - | - |
| probit               | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| tidex                | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| timex                | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| tokocrypto           | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| upbit                | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| wavesexchange        | Y | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| wazirx               | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| whitebit             | - | Limit<br>Market  | main<br>spot<br>margin<br>trade | Y | Y | - | - | - | - | - | - | - |
| woo                  | Y | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| xt                   | - | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| yobit                | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| zaif                 | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| zonda                | - | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
