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
  "Exchange":"dsr,binance",
  "Account":"bSpot,MAIN",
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
  "Link":"https://www.tradingview.com/chart/lEXSGNAV/",
  "Identity":"Your-Identity" 
}
```

The use of the DSR is ONLY for TradingView. You must have a symbol map file as outlined by the installation video.

In the `/home/Jackrabbit2/Config/dsr.cfg` file, I added the following,

```json
{ "Framework":"virtual","Account":"bSpot","Webhook":"http://1.2.3.4:80" }
```

If you don't use a identity for each exchange, then you can reuse the same DSR account multiple times. Please pay particular attention as the framework is listed as **virtual**. The webhook IP address of **1.2.3.4** must be your VPS IP address. TradingView requires Relay run on port 80, if you don't have a web server already using port 80. If you do have a web server, then you will need to "tuck" Relay under it or use the `RelayPassThru` program to connect them together.

Below is a blank TradingView form for creating alerts. We are going to fill in each component.

![TradingView alert form](https://github.com/rapmd73/JackrabbitRelay/blob/main/WikiImages/AlertMessage.png)

Now to fill in the TradingView alert form. Lets start with **condition**.

The condition is what triggers the alert. In the case of Jackrabbit TV, the condition will be either the [Jackrabbit.modulus.Analyzer](https://www.tradingview.com/script/qWMCapwQ-Jackrabbit-modulus-Analyzer/) or the [Jackrabbit.modulus.DCA](https://www.tradingview.com/script/JUHO8f5x-Jackrabbit-modulus-DCA/) modules.

Once you have set the condit to a signal generating script, you will need to click on the box that has the word *crossing* in it. This wil set the intended direction, either **Buy Asset** or **SELL ASSET**, for Jackrabbit modules. If you are using other TradingView scripts that generate signals, this will not be much different. The script will provide instructions in its description. For our example, pick BUY ASSET.

Now you will be given options of how often to allow the alert. I recomend that all buys be **ONCE PER BAR** and all sells/close be **ONCE PER MINUTE**, unless the timeframe is less then 1 minute, then sell/close at **ONCE PER BAR** as well. This will maximize and priortize you sell signals to capture profit as opportunistically as possible.

If your expiration time allows for **OPN ENDED*, put a check in that, otherwise select what is approprite to your TradingView subscription.

Checkmark the Webhook URL option and fill it in. The webhook url needs tp be **http://1.2.3.4:80**. Rember to replace the 1.2.3.4 with **YOUR** IP address. 

While **Alert Name** is not neccessary, it should be used to help track your alerts. I find that putting the name of the exchange or asset with a shortened reference to my strategy to be helpful.  For example, **Binance ADAUSDT Buy MMBD**, tells me that this alert is for the Binance exchange, trading ADA/USDT. It is a BUY alert using the Momentum/MACD/Bollingers Bands/DCA recipe. This is a reference I developed. You will need to develop an approach that works for you and is easy to keep track of.

Now we get to the hardest part of the form, that actual message body. This is where your alert message (payload) goes. Because we are using the TradingView remapping system of Relay, this will be a little easier, but there is still quite a bit of planning needed.

This message alert is specific to the [DSR](https://github.com/rapmd73/JackrabbitRelay/wiki/Virtual-Exchange-Broker-DSR#dsr-(duplicate-signal-remover)),

```json
{
  "Time":"{{time}}",
  "Recipe":"#ATR #RSI #DCA",
  "Action":"Buy",
  "Exchange":"dsr,kucoin",
  "Account":"Sandbox,MAIN",
  "Market":"Spot",
  "Asset":"{{ticker}}",
  "Price":"{{close}}",
  "AvgProfit":"{{plot_0}}",
  "LProfit":"{{plot_1}}",
  "TCycles":"{{plot_2}}",
  "CBuys":"{{plot_3}}",
  "MBCycle":"{{plot_4}}",
  "TBuys":"{{plot_5}}",
  "PSize":"1%",
  "Link":"https://www.tradingview.com/chart/lMQAJ6YU",
  "Identity":"YourIdentity"
}
```
