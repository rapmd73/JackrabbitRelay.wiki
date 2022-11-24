# Logs

Jackrabbit Relay is quite aggressive in logging activities. Here I will go through the varous logs that are generated.

## Files

Below is an example of what you will find in the `/home/Jackrabbit2/Logs` folder. In the vast majority of cases, the framework, exchange name, market, and asset are part of the file name of the log. Jackrabbit Relay logs can become quite extensive, so this breakdown improves monitoring and analysis of a given asset.

```bash
JackrabbitOliverTwist.log
JackrabbitRelay.log
PlaceOrder.binance.spot.binance.Sandbox.spot.BTCUSDT.log
PlaceOrder.binance.spot.binance.Sandbox.spot.TRXUSDT.log
PlaceOrder.binance.spot.log
PlaceOrder.binanceusdm.future.binanceusdm.Sandbox.future.BTCUSDT.log
PlaceOrder.binanceusdm.future.binanceusdm.Sandbox.future.TRXUSDT.log
PlaceOrder.bitmex.future.bitmex.Sandbox.swap.BTCUSDTUSDT.log
PlaceOrder.bitmex.spot.bitmex.Sandbox.spot.BTCUSDTUSDT.log
PlaceOrder.bitmex.spot.bitmex.Sandbox.swap.BTCUSDTUSDT.log
PlaceOrder.kucoinfutures.future.kucoinfutures.MAIN.future.TRXUSDTUSDT.log
PlaceOrder.kucoinfutures.future.kucoinfutures.MAIN.swap.TRXUSDTUSDT.log
PlaceOrder.kucoinfutures.future.log
PlaceOrder.kucoin.spot.kucoin.MAIN.spot.TRXUSDT.log
PlaceOrder.kucoin.spot.kucoin.Sandbox.spot.BTCUSDT.log
PlaceOrder.kucoin.spot.kucoin.Sandbox.spot.ETHUSDT.log
PlaceOrder.kucoin.spot.kucoin.Sandbox.spot.TRXUSDT.log
PlaceOrder.oanda.oanda.MAIN.EURUSD.log
PlaceOrder.phemex.spot.phemex.Sandbox.spot.TRXUSDT.log
```

### JackrabbitRelay

The `JackrabbitRelay.log` covers all conections to the Jackrabbit Relay server. Here you will find all details of any connection. **Check it often**. Your security should **NOT** allow any connections unless you explicitly allow them.  The example here shows what you might see on an exposed server.

Typically spaking, you should see *ONLY* addresses referenced in the `IPList.cfg` file. If you are using Apache as a "cover" server, then this will assist in finding holes and leakes in security as your Apache configuration should mirror `IPList.cfg`.

```bash
2022-11-22 20:31:07.637779 0.0.0.1.0        Jackrabbit Relay
2022-11-23 15:15:04.377907 127.0.0.1        ('POST / HTTP/1.1', '200', '-')
2022-11-23 15:15:18.180722 127.0.0.1        ('POST / HTTP/1.1', '200', '-')
2022-11-23 15:15:32.625037 127.0.0.1        ('POST / HTTP/1.1', '200', '-')
2022-11-23 15:15:47.919102 127.0.0.1        ('POST / HTTP/1.1', '200', '-')
2022-11-23 18:03:12.520817 167.248.133.61   ('GET / HTTP/1.1', '200', '-')
2022-11-23 18:03:12.642649 167.248.133.61   (<HTTPStatus.HTTP_VERSION_NOT_SUPPORTED: 505>, 'Invalid HTTP version (2.0)')
2022-11-23 18:03:12.643400 167.248.133.61   ('PRI * HTTP/2.0', '505', '-')
2022-11-23 18:03:12.679651 167.248.133.61   ('GET /favicon.ico HTTP/1.1', '200', '-')
2022-11-23 19:01:37.276629 127.0.0.1        ('POST / HTTP/1.1', '200', '-')
2022-11-23 19:01:37.736410 127.0.0.1        ('POST / HTTP/1.1', '200', '-')
2022-11-23 19:01:46.150983 127.0.0.1        ('POST / HTTP/1.1', '200', '-')
2022-11-23 19:01:46.573286 127.0.0.1        ('POST / HTTP/1.1', '200', '-')
```

### PlaceOrder

These logs are the bulk of the logging system and contain details of each and every order placed.

**ALL** order in these logs have a very distinctive layout to track and trace any errors. All orders **ALWAYS** start with the PlaceOrder versn and end with the elapsed time to complete the transaction.  If you have a log entry that does **NOT** contain both, please file a support ticket.

The breakdown of this log is simple and intuitive following this format:

   1. The order (commonly refered to as payload in the support server) is listed. Your identity will **NOT** be listed.
   2. If you are using TradingView and are using its `{{ticker}}` macro, then the asset will e remap back to the exchange accepted value.
   3. Minimum accepted amount and costs by the exchange.


```bash
2022-11-24 15:47:08.972100 3612957 PlaceOrder SPOT 0.0.0.1.0
2022-11-24 15:47:08.972779 3612957 Order parsed
2022-11-24 15:47:08.973710 3612957 |- Exchange: binance
2022-11-24 15:47:08.974014 3612957 |- Market: spot
2022-11-24 15:47:08.974279 3612957 |- Account: Sandbox
2022-11-24 15:47:08.974540 3612957 |- Action: buy
2022-11-24 15:47:08.974751 3612957 |- Asset: TRXUSDT
2022-11-24 15:47:08.974955 3612957 |- RemapSymbol: Yes
2022-11-24 15:47:08.975146 3612957 |- Quote: 15
2022-11-24 15:47:08.975338 3612957 |- OrderType: market
2022-11-24 15:47:08.975531 3612957 TradingView Symbol Remap
2022-11-24 15:47:08.975722 3612957 |- In: TRXUSDT
2022-11-24 15:47:08.976030 3612957 |- Out: TRX/USDT
2022-11-24 15:47:10.267467 3612957 Previous Balance: 423695.60000000 TRX
2022-11-24 15:47:10.267690 3612957 Placing Order
2022-11-24 15:47:10.267771 3612957 |- Asset: TRX/USDT
2022-11-24 15:47:10.267822 3612957 |- Action: buy
2022-11-24 15:47:10.267869 3612957 |- Amount: 284.84618306
2022-11-24 15:47:10.267914 3612957 |- Price: 0.05266000
2022-11-24 15:47:10.267957 3612957 |- Total: 15.00000000
2022-11-24 15:47:10.416252 3612957 |- Order Confirmation ID: 1736797
2022-11-24 15:47:11.665466 3612957 New Balance: 429103.80000000 TRX
2022-11-24 15:47:12.778368 3612957 Processing Completed: 0:00:04.270199 seconds
```