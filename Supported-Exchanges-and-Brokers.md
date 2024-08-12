# Supported Exchanges/Brokers

## Special Considerations

Exchanges that do not have a TestNet should be considered higher risk. These exchanges function only on *real* money with no way to validate your trading approach safely. Please use extreme care.

Exchanges that do **NOT** have a public API **WIL** have IP filtering and are all but guarenteed to have some from of KYC (know your customer) verification. Even with a public API, many exchanges use IP filtering.

## Forex Brokers
### Confirmed working brokers

   1. oanda (via demo and live account)

## Cryptocurrency Exchanges
### Confirmed working exchanges

   1. binance (via testnet)
   1. binanceusdm (via testnet)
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

Not all market types support trading. Some market types are for exchange usage only. Please consult your exchange API documentation for proper trading market types. The exchange/config ID column is the references used as the configuration file name, for example, the Binance futures market configuration file is `binanceusdm.cfg`. None of these links are affiliate links. If you wish to support this project, please become a [sponsor](https://github.com/sponsors/rapmd73).

The public API test is conducted from a server located in the United States. The test requires that market, ticker, OHLCV, and orderbook data be readable without having to log in to the exchange. The importance of public access is that you are avle to verify the the market is transparent. While there is never any guarentees that the echange is fair, having transparency does help in making informed descisions.

| Exchange | Public<br>API| TestNet | Maker<br>Fee (%) | Taker<br>Fee (%) | Order types | Market type | API | SECRET | UserID | UserLogin | Passphrase | 2Factor | PrivateKey | LoginWallet | Token |
|:--|:-:|:-:|:-:|:-:|:--|:--|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
| [ace](https://ace.io/) | Y | - | 0.05 | 0.1 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [alpaca](https://alpaca.markets) | - | Y | 0.15 | 0.25 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [ascendex](https://ascendex.com) | Y | Y | 0.2 | 0.2 | Limit<br>Market  | spot<br>swap<br>margin | Y | Y | - | - | - | - | - | - | - | - |
| [bequant](https://bequant.io) | Y | Y | 0.09 | 0.09 | Limit<br>Market  | spot<br>funding<br>swap<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [bigone](https://big.one) | Y | - | 0.1 | 0.1 | Limit<br>ONLY    | spot<br>fund<br>funding<br>future<br>swap | Y | Y | - | - | - | - | - | - | - | - |
| [binance](https://www.binance.com) | - | Y | 0.1 | 0.1 | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>swap<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - | - |
| [binancecoinm](https://www.binance.com) | - | Y | 0.1 | 0.1 | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>swap<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - | - |
| [binanceus](https://www.binance.us) | Y | Y | 0.1 | 0.1 | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>swap<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - | - |
| [binanceusdm](https://www.binance.com) | - | Y | 0.1 | 0.1 | Limit<br>Market  | main<br>spot<br>funding<br>margin<br>cross<br>future<br>delivery<br>linear<br>swap<br>inverse<br>option | Y | Y | - | - | - | - | - | - | - | - |
| [bingx](https://bingx.com/) | Y | Y | 0.1 | 0.1 | Limit<br>Market  | spot<br>swap<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [bit2c](https://www.bit2c.co.il) | Y | - | 2.5 | 3.0 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitbank](https://bitbank.cc/) | Y | - | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitbay](https://zondaglobal.com) | Y | - | 0.0 | 0.1 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitbns](https://bitbns.com) | Y | - | 0.25 | 0.25 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitcoincom](https://fmfw.io) | Y | Y | 0.5 | 0.5 | Limit<br>Market  | spot<br>funding<br>swap<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [bitfinex](https://www.bitfinex.com) | Y | - | 0.1 | 0.2 | Limit<br>Market  | spot<br>margin<br>funding<br>swap | Y | Y | - | - | - | - | - | - | - | - |
| [bitfinex2](https://www.bitfinex.com) | Y | - | 0.1 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitflyer](https://bitflyer.com) | Y | - | 0.2 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitget](https://www.bitget.com) | Y | - | UKNW+ | UKNW+ | Limit<br>ONLY    | spot<br>cross<br>isolated<br>swap<br>usdc_swap<br>future<br>p2p | Y | Y | - | - | - | Y | - | - | - | - |
| [bithumb](https://www.bithumb.com) | Y | - | 0.25 | 0.25 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitmart](https://www.bitmart.com/) | Y | - | 0.35 | 0.4 | Limit<br>ONLY    | spot<br>swap | Y | Y | Y | - | - | - | - | - | - | - |
| [bitmex](https://www.bitmex.com) | Y | Y | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitopro](https://www.bitopro.com) | Y | - | 0.1 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitpanda](https://onetrading.com/) | - | - | 0.1 | 0.15 | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - | - |
| [bitrue](https://www.bitrue.com) | Y | - | 0.098 | 0.098 | Limit<br>ONLY    | spot<br>future<br>swap<br>funding<br>fund<br>contract | Y | Y | - | - | - | - | - | - | - | - |
| [bitso](https://bitso.com) | Y | Y | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitstamp](https://www.bitstamp.net) | Y | - | 0.5 | 0.5 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitteam](https://bit.team/) | Y | - | 0.2 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bitvavo](https://bitvavo.com/) | Y | - | 0.2 | 0.25 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bl3p](https://bl3p.eu) | Y | - | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [blockchaincom](https://blockchain.com) | Y | Y | UKNW+ | UKNW+ | Limit<br>Market  | spot | - | Y | - | - | - | - | - | - | - | - |
| [blofin](https://www.blofin.com) | Y | - | UKNW+ | UKNW+ | Limit<br>ONLY    | swap<br>future | Y | Y | - | - | - | Y | - | - | - | - |
| [btcalpha](https://btc-alpha.com) | Y | - | 0.2 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [btcbox](https://www.btcbox.co.jp/) | Y | - | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [btcmarkets](https://btcmarkets.net) | Y | - | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [btcturk](https://www.btcturk.com) | Y | - | 0.05 | 0.09 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [bybit](https://www.bybit.com) | - | Y | 0.01 | 0.075 | Limit<br>ONLY    | spot<br>margin<br>future<br>swap<br>option<br>investment<br>unified<br>funding<br>fund<br>contract | Y | Y | - | - | - | - | - | - | - | - |
| [cex](https://cex.io) | Y | - | 0.16 | 0.25 | Limit<br>ONLY    | spot | Y | Y | Y | - | - | - | - | - | - | - |
| [coinbase](https://www.coinbase.com) | Y | - | 0.6 | 1.2 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [coinbaseadvanced](https://www.coinbase.com) | Y | - | 0.6 | 1.2 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [coinbaseexchange](https://coinbase.com/) | Y | Y | 0.4 | 0.6 | Limit<br>Market  | spot | Y | Y | - | - | - | Y | - | - | - | - |
| [coinbaseinternational](https://international.coinbase.com) | Y | Y | 0.2 | 0.4 | Limit<br>Market  | spot | Y | Y | - | - | - | Y | - | - | - | - |
| [coincheck](https://coincheck.com) | Y | - | 0.0 | 0.0 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [coinex](https://www.coinex.com) | Y | - | 0.1 | 0.1 | Limit<br>ONLY    | spot<br>margin<br>swap | Y | Y | - | - | - | - | - | - | - | - |
| [coinlist](https://coinlist.co) | Y | - | 0.25 | 0.45 | Limit<br>Market  | CoinList Pro<br>CoinList Pro trading account<br>Pro<br>pro<br>trade<br>trading<br>CoinList<br>CoinList wallet<br>Wallet<br>wallet<br>fund<br>funding | Y | Y | - | - | - | - | - | - | - | - |
| [coinmate](https://coinmate.io) | Y | - | 0.4 | 0.6 | Limit<br>Market  | spot | Y | Y | Y | - | - | - | - | - | - | - |
| [coinmetro](https://coinmetro.com/) | Y | Y | 0.0 | 0.1 | Limit<br>Market  | spot | - | - | Y | - | - | - | - | - | - | Y |
| [coinone](https://coinone.co.kr) | Y | - | 0.2 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [coinsph](https://coins.ph/) | Y | - | 0.25 | 0.3 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [coinspot](https://www.coinspot.com.au) | Y | - | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [cryptocom](https://crypto.com/) | Y | Y | 0.4 | 0.4 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [currencycom](https://www.currency.com) | Y | Y | 0.2 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [delta](https://www.delta.exchange) | Y | Y | 0.1 | 0.15 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [deribit](https://www.deribit.com) | Y | Y | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [digifinex](https://www.digifinex.com) | Y | - | 0.2 | 0.2 | Limit<br>ONLY    | spot<br>margin<br>OTC | Y | Y | - | - | - | - | - | - | - | - |
| [exmo](https://exmo.me) | Y | - | 0.4 | 0.4 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [fmfwio](https://fmfw.io) | Y | Y | 0.5 | 0.5 | Limit<br>Market  | spot<br>funding<br>swap<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [gate](https://gate.io/) | Y | Y | 0.2 | 0.2 | Limit<br>ONLY    | funding<br>spot<br>margin<br>cross_margin<br>cross<br>isolated<br>swap<br>future<br>futures<br>delivery<br>option<br>options | Y | Y | - | - | - | - | - | - | - | - |
| [gateio](https://gate.io/) | Y | Y | 0.2 | 0.2 | Limit<br>ONLY    | funding<br>spot<br>margin<br>cross_margin<br>cross<br>isolated<br>swap<br>future<br>futures<br>delivery<br>option<br>options | Y | Y | - | - | - | - | - | - | - | - |
| [gemini](https://gemini.com/) | Y | Y | 0.2 | 0.4 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [hitbtc](https://hitbtc.com) | Y | Y | 0.09 | 0.09 | Limit<br>Market  | spot<br>funding<br>swap<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [hitbtc3](https://hitbtc.com) | Y | Y | 0.09 | 0.09 | Limit<br>Market  | spot<br>funding<br>swap<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [hollaex](https://hollaex.com) | Y | Y | 0.1 | 0.1 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [htx](https://www.huobi.com) | - | - | 0.2 | 0.2 | Limit<br>ONLY    | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [huobi](https://www.huobi.com) | - | - | 0.2 | 0.2 | Limit<br>ONLY    | spot<br>funding<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [huobijp](https://www.huobi.co.jp) | - | - | 0.2 | 0.2 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [hyperliquid](https://hyperliquid.xyz) | Y | Y | UKNW+ | UKNW+ | Limit<br>Market  | spot | - | - | - | - | - | - | - | Y | Y | - |
| [idex](https://idex.io) | - | Y | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | Y | Y | - |
| [independentreserve](https://www.independentreserve.com) | Y | - | 0.5 | 0.5 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [indodax](https://www.indodax.com) | Y | - | 0 | 0.3 | Limit<br>Market  | 1m<br>15m<br>30m<br>1h<br>4h<br>1d<br>3d<br>1w | Y | Y | - | - | - | - | - | - | - | - |
| [kraken](https://www.kraken.com) | Y | - | 0.16 | 0.26 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [krakenfutures](https://futures.kraken.com/) | Y | Y | 0.02 | 0.05 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [kucoin](https://www.kucoin.com) | Y | - | 0.1 | 0.1 | Limit<br>Market  | spot<br>margin<br>cross<br>isolated<br>main<br>funding<br>future<br>swap<br>mining<br>hf | Y | Y | - | - | - | Y | - | - | - | - |
| [kucoinfutures](https://futures.kucoin.com/) | Y | - | 0.02 | 0.06 | Limit<br>Market  | spot<br>margin<br>cross<br>isolated<br>main<br>funding<br>future<br>swap<br>mining<br>hf | Y | Y | - | - | - | Y | - | - | - | - |
| [kuna](https://kuna.io) | Y | - | 0.25 | 0.25 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [latoken](https://latoken.com) | Y | - | 0.49 | 0.49 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [lbank](https://www.lbank.com) | Y | - | 0.1 | 0.1 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [luno](https://www.luno.com) | Y | - | 0.0 | 0.1 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [lykke](https://www.lykke.com) | - | - | 0 | 0 | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - | - |
| [mercado](https://www.mercadobitcoin.com.br) | - | - | 0.3 | 0.7 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [mexc](https://www.mexc.com/) | Y | - | 0.2 | 0.2 | Limit<br>ONLY    | spot<br>swap | Y | Y | - | - | - | - | - | - | - | - |
| [ndax](https://ndax.io) | Y | Y | 0.2 | 0.25 | Limit<br>Market  | spot | Y | Y | Y | - | Y | Y | - | - | - | - |
| [novadax](https://www.novadax.com.br) | Y | - | 0.25 | 0.5 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [oceanex](https://www.oceanex.pro.com) | Y | - | 0.1 | 0.1 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [okcoin](https://www.okcoin.com) | Y | Y | 0.1 | 0.2 | Limit<br>ONLY    | classic<br>spot<br>funding<br>main<br>unified | Y | Y | - | - | - | Y | - | - | - | - |
| [okx](https://www.okx.com) | Y | Y | 0.1 | 0.15 | Limit<br>ONLY    | funding<br>trading<br>spot<br>future<br>futures<br>margin<br>swap<br>option | Y | Y | - | - | - | Y | - | - | - | - |
| [onetrading](https://onetrading.com/) | - | - | 0.1 | 0.15 | Limit<br>Market  | spot | Y | - | - | - | - | - | - | - | - | - |
| [oxfun](https://ox.fun/) | Y | Y | 0.02 | 0.07 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [p2b](https://p2pb2b.com/) | Y | - | 20.0 | 20.0 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [paradex](https://www.paradex.trade/) | Y | Y | UKNW+ | UKNW+ | Limit<br>Market  | spot | - | - | - | - | - | - | - | Y | Y | - |
| [paymium](https://www.paymium.com) | Y | - | -0.1 | 0.5 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [phemex](https://phemex.com) | Y | Y | 0.1 | 0.1 | Limit<br>Market  | spot<br>swap | Y | Y | - | - | - | - | - | - | - | - |
| [poloniex](https://www.poloniex.com) | Y | Y | 0.09 | 0.09 | Limit<br>ONLY    | spot<br>future | Y | Y | - | - | - | - | - | - | - | - |
| [poloniexfutures](https://www.poloniex.com) | Y | - | 0.01 | 0.075 | Limit<br>Market  | spot | Y | Y | - | - | - | Y | - | - | - | - |
| [probit](https://www.probit.com) | Y | - | 0.2 | 0.2 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [timex](https://timex.io) | Y | - | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [tokocrypto](https://tokocrypto.com) | - | - | 0.75 | 0.75 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [tradeogre](https://tradeogre.com) | Y | - | 0.2 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [upbit](https://upbit.com) | Y | - | 0.25 | 0.25 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [vertex](https://vertexprotocol.com/) | Y | Y | UKNW+ | UKNW+ | Limit<br>Market  | spot | - | - | - | - | - | - | - | Y | Y | - |
| [wavesexchange](https://wx.network) | Y | Y | UKNW+ | UKNW+ | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [wazirx](https://wazirx.com) | Y | - | UKNW+ | UKNW+ | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [whitebit](https://www.whitebit.com) | Y | - | 0.1 | 0.1 | Limit<br>Market  | funding<br>main<br>spot<br>margin<br>trade | Y | Y | - | - | - | - | - | - | - | - |
| [woo](https://woo.org/) | - | Y | 0.02 | 0.05 | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [woofipro](https://dex.woo.org) | - | Y | 0.02 | 0.05 | Limit<br>Market  | spot | Y | Y | - | Y | - | - | - | - | - | - |
| [xt](https://xt.com) | Y | - | UKNW+ | UKNW+ | Limit<br>ONLY    | spot | Y | Y | - | - | - | - | - | - | - | - |
| [yobit](https://www.yobit.net) | Y | - | 0.2 | 0.2 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [zaif](https://zaif.jp) | Y | - | 0.0 | 0.1 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
| [zonda](https://zondaglobal.com) | Y | - | 0.0 | 0.1 | Limit<br>Market  | spot | Y | Y | - | - | - | - | - | - | - | - |
