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
PlaceOrder.dsr.log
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