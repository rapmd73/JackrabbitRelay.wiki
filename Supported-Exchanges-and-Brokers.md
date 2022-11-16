# Supported Exchanges/Brokers

## Forex Brokers
### Confirmed working brokers

   1. oanda

## Cryptocurrency Exchanges
### Confirmed working exchanges

   1. binance (partially, closing a position is still bugged. Buy/Sell fixed amount work fine.)
   1. ftx
   1. ftxus
   1. kraken
   1. kucoin

### Theoretically supported

This is a theoretical list. The exchange name listed below is what MUST be used in your alert message to interact with a given exchange. Some exchanges may NOT work, but I have no way of testing them due to legal or juristional limitations/requirements. Fields with a **Y** in them are **REQUIRED** by the exchange for login credentials.

For example, Kucoin and BitGet requires a password (PassPhrase), so the following MUST be in your exchange config file:

```
"Passphrase":"blah",
```

BitMart requires an **UserID**:

```
"UserID":"blah",
```

The column name **IS** the Jackrabbit Relay configuration element reference and it is **CASE SENSITIVE**. Be aware that this table scrolls left/right.

| Exchange | Order types | API | SECRET | UserID | UserLogin | Passphrase | 2Factor | PrivateKey | LoginWallet | Token |
|:--|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| aax                  | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| alpaca               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| ascendex             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bequant              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bibox                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bigone               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| binance              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| binancecoinm         | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| binanceus            | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| binanceusdm          | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bit2c                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitbank              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitbay               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitbns               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitcoincom           | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitfinex             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitfinex2            | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitflyer             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitforex             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitget               | Limit ONLY       | Y | Y | - | - | Y | - | - | - | - |
| bithumb              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitmart              | Limit ONLY       | Y | Y | Y | - | - | - | - | - | - |
| bitmex               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitopro              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitpanda             | Limit and Market | Y | - | - | - | - | - | - | - | - |
| bitrue               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitso                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitstamp             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitstamp1            | Limit and Market | Y | Y | Y | - | - | - | - | - | - |
| bittrex              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bitvavo              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bkex                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bl3p                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| blockchaincom        | Limit and Market | - | Y | - | - | - | - | - | - | - |
| btcalpha             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| btcbox               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| btcex                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| btcmarkets           | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| btctradeua           | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| btcturk              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| buda                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bw                   | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| bybit                | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| bytetrade            | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| cex                  | Limit ONLY       | Y | Y | Y | - | - | - | - | - | - |
| coinbase             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| coinbaseprime        | Limit and Market | Y | Y | - | - | Y | - | - | - | - |
| coinbasepro          | Limit and Market | Y | Y | - | - | Y | - | - | - | - |
| coincheck            | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| coinex               | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| coinfalcon           | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| coinmate             | Limit and Market | Y | Y | Y | - | - | - | - | - | - |
| coinone              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| coinspot             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| crex24               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| cryptocom            | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| currencycom          | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| delta                | Limit and Market | Y | - | - | - | - | - | - | - | - |
| deribit              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| digifinex            | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| exmo                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| flowbtc              | Limit and Market | Y | Y | Y | Y | Y | - | - | - | - |
| fmfwio               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| gate                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| gateio               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| gemini               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| hitbtc               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| hitbtc3              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| hollaex              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| huobi                | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| huobijp              | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| huobipro             | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| idex                 | Limit and Market | Y | Y | - | - | - | - | Y | Y | - |
| independentreserve   | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| indodax              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| itbit                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| kraken               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| kucoin               | Limit and Market | Y | Y | - | - | Y | - | - | - | - |
| kucoinfutures        | Limit and Market | Y | Y | - | - | Y | - | - | - | - |
| kuna                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| latoken              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| lbank                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| lbank2               | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| liquid               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| luno                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| lykke                | Limit and Market | Y | - | - | - | - | - | - | - | - |
| mercado              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| mexc                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| mexc3                | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| ndax                 | Limit and Market | Y | Y | Y | Y | Y | - | - | - | - |
| novadax              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| oceanex              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| okcoin               | Limit ONLY       | Y | Y | - | - | Y | - | - | - | - |
| okex                 | Limit ONLY       | Y | Y | - | - | Y | - | - | - | - |
| okex5                | Limit ONLY       | Y | Y | - | - | Y | - | - | - | - |
| okx                  | Limit ONLY       | Y | Y | - | - | Y | - | - | - | - |
| paymium              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| phemex               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| poloniex             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| probit               | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| qtrade               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| ripio                | Limit and Market | Y | - | - | - | - | - | - | - | - |
| stex                 | Limit and Market | - | - | - | - | - | - | - | - | Y |
| therock              | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| tidex                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| timex                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| tokocrypto           | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| upbit                | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| wavesexchange        | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| wazirx               | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| whitebit             | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| woo                  | Limit ONLY       | Y | Y | - | - | - | - | - | - | - |
| yobit                | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| zaif                 | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| zb                   | Limit and Market | Y | Y | - | - | - | - | - | - | - |
| zipmex               | Limit and Market | Y | Y | Y | Y | Y | - | - | - | - |
| zonda                | Limit and Market | Y | Y | - | - | - | - | - | - | - |