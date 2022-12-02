# Step-by-step guide to live trading with TradingView

This wis a step by step demonstration of setting up TradingView with Jackrabbit Relay for live trading. Please be aware of the risks of live trading and have a properly vetted strategy with a plan for dealing with a worst case scenarion situation.

For the purposes of this example, I will be using Jackrabbit TV, a carefully crafted trading paradigm for TradingView that is accemulation based. I will specifically be using a recipe (combination) of [MACD, Bollinger Bands, and AROON, coupled with DCA](https://rapmd.net/cgi-bin/TradesList?binance.Sandbox.LTCUSDT.MACD.BBands.AROON.DCA) as the driving algorithm for buys and sells. I chose this particular recipe because it represents a nice balance between defensiveness and aggressiveness.

## The TradingView payload (alert message)

Here is the message alert or payload we are going to use. Please be aware that the payload is very specific to the [DSR](https://github.com/rapmd73/JackrabbitRelay/wiki/Virtual-Exchange-Broker-DSR#dsr-(duplicate-signal-remover)). More information can be found by following the link.

```json
{
  "Time":"{{time}}",
  "Recipe":"#Momentum #MACD #AROON #DCA",
  "Action":"Buy",
  "Exchange":"dsr,oanda",
  "Account":"OANDA,MAIN",
  "Asset":"{{ticker}}",
  "Units":"1",
  "Price":"{{close}}",
  "AvgProfit":"{{plot_0}}",
  "LProfit":"{{plot_1}}",
  "TCycles":"{{plot_2}}",
  "CBuys":"{{plot_3}}",
  "MBCycle":"{{plot_4}}",
  "TBuys":"{{plot_5}}",
  "RemapSymbol":"Yes",
  "Link":"https://www.tradingview.com/chart/naYu8oKU/",
  "Identity":"Your-Identity" 
}
```

The use of the DSR is ONLY for TradingView. You must have a symbol map file as outlined by the installation video.