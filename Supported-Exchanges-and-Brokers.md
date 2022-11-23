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

| Exchange<br>Config ID | Order types | Market type | API | SECRET | UserID | UserLogin | Passphrase | 2Factor | PrivateKey | LoginWallet | Token |
|:--|:--|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| aax                  | Limit<br>Market  | spot<br>future<br>otc<br>saving | Y | Y | - | - | - | - | - | - | - |
| alpaca               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| ascendex             | Limit<br>Market  | spot<br>swap<br>future<br>margin | Y | Y | - | - | - | - | - | - | - |
| bequant              | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| bibox                | Limit<br>Market  | base<br>credit | Y | Y | - | - | - | - | - | - | - |
| bigone               | Limit<br>Market  | spot<br>funding<br>future<br>swap | Y | Y | - | - | - | - | - | - | - |
| binance              | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery | Y | Y | - | - | - | - | - | - | - |
| binancecoinm         | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery | Y | Y | - | - | - | - | - | - | - |
| binanceus            | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery | Y | Y | - | - | - | - | - | - | - |
| binanceusdm          | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery | Y | Y | - | - | - | - | - | - | - |
| bit2c                | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbank              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbay               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitbns               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitcoincom           | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| bitfinex             | Limit<br>Market  | spot<br>margin<br>funding<br>swap | Y | Y | - | - | - | - | - | - | - |
| bitfinex2            | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitflyer             | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitforex             | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitget               | Limit<br>ONLY    | spot<br>swap | Y | Y | - | - | Y | - | - | - | - |
| bithumb              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitmart              | Limit<br>ONLY    | spot | Y | Y | Y | - | - | - | - | - | - |
| bitmex               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitopro              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitpanda             | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - |
| bitrue               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitso                | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitstamp             | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitstamp1            | Limit<br>Market  | spot | Y | Y | Y | - | - | - | - | - | - |
| bittrex              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bitvavo              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bkex                 | Limit<br>Market  | spot<br>contract | Y | Y | - | - | - | - | - | - | - |
| bl3p                 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| blockchaincom        | Limit<br>Market  | spot | - | Y | - | - | - | - | - | - | - |
| btcalpha             | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcbox               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcex                | Limit<br>Market  | wallet<br>spot<br>perpetual<br>margin<br>swap<br>BTC<br>ETH | Y | Y | - | - | - | - | - | - | - |
| btcmarkets           | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btctradeua           | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| btcturk              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| buda                 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bw                   | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| bybit                | Limit<br>ONLY    | spot<br>margin<br>future<br>swap<br>option<br>investment<br>unified<br>funding | Y | Y | - | - | - | - | - | - | - |
| bytetrade            | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| cex                  | Limit<br>ONLY    | spot | Y | Y | Y | - | - | - | - | - | - |
| coinbase             | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinbaseprime        | Limit<br>Market  | spot | Y | Y | - | - | Y | - | - | - | - |
| coinbasepro          | Limit<br>Market  | spot | Y | Y | - | - | Y | - | - | - | - |
| coincheck            | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinex               | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| coinfalcon           | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinmate             | Limit<br>Market  | spot | Y | Y | Y | - | - | - | - | - | - |
| coinone              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| coinspot             | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| crex24               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| cryptocom            | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| currencycom          | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| delta                | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - |
| deribit              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| digifinex            | Limit<br>Market  | spot<br>margin<br>OTC | Y | Y | - | - | - | - | - | - | - |
| exmo                 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| flowbtc              | Limit<br>Market  | spot | Y | Y | Y | Y | Y | - | - | - | - |
| fmfwio               | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| gate                 | Limit<br>Market  | funding<br>spot<br>margin<br>cross_margin<br>cross<br>isolated<br>swap<br>future<br>futures<br>delivery | Y | Y | - | - | - | - | - | - | - |
| gateio               | Limit<br>Market  | funding<br>spot<br>margin<br>cross_margin<br>cross<br>isolated<br>swap<br>future<br>futures<br>delivery | Y | Y | - | - | - | - | - | - | - |
| gemini               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| hitbtc               | Limit<br>Market  | funding<br>spot | Y | Y | - | - | - | - | - | - | - |
| hitbtc3              | Limit<br>Market  | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| hollaex              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| huobi                | Limit<br>ONLY    | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| huobijp              | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| huobipro             | Limit<br>ONLY    | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - |
| idex                 | Limit<br>Market  | spot | Y | Y | - | - | - | - | Y | Y | - |
| independentreserve   | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| indodax              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| itbit                | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| kraken               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| kucoin               | Limit<br>Market  | spot<br>margin<br>cross<br>isolated<br>main<br>funding<br>future<br>mining | Y | Y | - | - | Y | - | - | - | - |
| kucoinfutures        | Limit<br>Market  | spot<br>margin<br>cross<br>isolated<br>main<br>funding<br>future<br>mining | Y | Y | - | - | Y | - | - | - | - |
| kuna                 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| latoken              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lbank                | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lbank2               | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| liquid               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| luno                 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| lykke                | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - |
| mercado              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| mexc                 | Limit<br>Market  | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| mexc3                | Limit<br>ONLY    | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| ndax                 | Limit<br>Market  | spot | Y | Y | Y | Y | Y | - | - | - | - |
| novadax              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| oceanex              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| okcoin               | Limit<br>ONLY    | spot<br>funding<br>main | Y | Y | - | - | Y | - | - | - | - |
| okex                 | Limit<br>ONLY    | spot<br>future<br>futures<br>margin<br>funding<br>swap<br>option<br>trading | Y | Y | - | - | Y | - | - | - | - |
| okex5                | Limit<br>ONLY    | spot<br>future<br>futures<br>margin<br>funding<br>swap<br>option<br>trading | Y | Y | - | - | Y | - | - | - | - |
| okx                  | Limit<br>ONLY    | spot<br>future<br>futures<br>margin<br>funding<br>swap<br>option<br>trading | Y | Y | - | - | Y | - | - | - | - |
| paymium              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| phemex               | Limit<br>Market  | spot<br>future | Y | Y | - | - | - | - | - | - | - |
| poloniex             | Limit<br>Market  | spot<br>future | Y | Y | - | - | - | - | - | - | - |
| probit               | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| qtrade               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| ripio                | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - |
| stex                 | Limit<br>Market  | spot<br>hold<br>funding<br>referal | - | - | - | - | - | - | - | - | Y |
| therock              | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| tidex                | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| timex                | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| tokocrypto           | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| upbit                | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| wavesexchange        | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| wazirx               | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| whitebit             | Limit<br>Market  | main<br>spot<br>margin<br>trade | Y | Y | - | - | - | - | - | - | - |
| woo                  | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - |
| yobit                | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| zaif                 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |
| zb                   | Limit<br>Market  | spot<br>swap | Y | Y | - | - | - | - | - | - | - |
| zipmex               | Limit<br>Market  | spot | Y | Y | Y | Y | Y | - | - | - | - |
| zonda                | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - |