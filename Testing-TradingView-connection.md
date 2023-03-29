# Testing TradingView connection

This content is a technical guide on how to test the connection between TradingView and Jackrabbit Relay. If you are interested in using TradingView and Jackrabbit Relay for trading, this guide can help you ensure that your connection is functioning properly.

The guide outlines the steps and configurations required to perform the test and provides a TradingView script and a program to facilitate the testing process. It also includes setup instructions, such as the TradingView alert message that can be used for testing purposes, and the exchange required for the tester place order program.

This guide is an essential resource for anyone who is new to using TradingView and Jackrabbit Relay and wants to ensure that their connection is working correctly. After testing your connection, the guide also provides a link to a step-by-step guide for setting up live trading.

## Testing method

### Tester virtual exchange

Jackrabbit Relay provides both a TradingView script and place order program to facilitate testing.

In the Extras folder is the script that can be copied/pasted into TradingView's pine editor, or you can use this link,

[Pine Script Signal Generator](https://www.tradingview.com/script/xBRGQTy0-Signal-generator/)

## Setup

As a *virtual exchange*, the tester has a configuration file in the Config folder,

```JSON
# Tester - Virtual Exchange Framework                                                                                                 # Virtual exchanges do NOT follow regular exchange requirements. They can be any                                                      # modifier the developer has in mind. The MUST have all the basic requirements                                                        # of an exchange though, including Identity, including and expecially a webhook.                                                      # The virtual exchange is responsible for sending the modified payload to the                                                         # Relay server thru the webhook.                                                                                                      # A webhook may not be needed if the virtual exchange does not actually send                                                          # orders on. A ligitimate case study would be a full paper trading exchange that                                                      # only analyzes the market or a machine learning process that strictly collects                                                       # data for its own analysis.                                                                                                          
# Virtual exchange setting must be validated by developer.

# Remember that security is FULLY enforced, no exceptions, not evern for virtual
# exchanges.

# They may or may not need a login or API. Set be developer. This config is for
# the tester for TradingView.

# Account is one of the validating elements from the payload. It IS required.

{ "Framework":"virtual","Account":"TestBox" }
```

This file sets the requirements for the tester virtual exchange.

Use the following or something similar for your TradingView alert message, *order payload* (any asset can be used and no actual trades will be placed),

```json
{ 
  "Exchange":"tester",
  "Market":"Spot",
  "Account":"Sandbox",
  "Action":"Buy",
  "Asset":"AAVE/USD",
  "Identity":"Your Identity" 
}
```

The **tester** exchange allow the tester place order program to be used. It simple logs the message in the Logs folder. Be sure to read the `/home/Jackrabbit2/Config/tester.cfg` file for more details. Once you have verified that your connection is stable, this proceed to the next test.

Common issues are with the identity or JSON payload structure. Using a JSON validator from anywhere on the web can highlight any issues quickly. Identity issues will show up in the logs.

### DSR testing

Please refer to the [DSR setup information](https://github.com/rapmd73/JackrabbitRelay/wiki/Virtual-Exchange-Broker-DSR) for a detailed explaination of these elements.

Here is a base example of the `dsr.cfg` file,

```JSON
# DSR - Virtual Exchange Framework

# Virtual exchanges do NOT follow regular exchange requirements. They can be any
# modifier the developer has in mind. The MUST have all the basic requirements
# of an exchange though, including Identity, including and expecially a webhook.
# The virtual exchange is responsible for sending the modified payload to the
# Relay server thru the webhook.

# A webhook may not be needed if the virtual exchange does not actually send
# orders on. A ligitimate case study would be a full paper trading exchange that
# only analyzes the market or a machine learning process that strictly collects
# data for its own analysis.

# Virtual exchange setting must be validated by developer.

# Remember that security is FULLY enforced, no exceptions, not evern for virtual
# exchanges.

# They may or may not need a login or API. Set be developer. This config is or
# the DSR (duplicate signal remover) for TradingView.

# Account is one of the validating elements from the payload. It IS required.

{ "Framework":"virtual","Account":"OANDA","Webhook":"http://127.0.0.1:7732" }
{ "Framework":"virtual","Account":"Sandbox","Webhook":"http://127.0.0.1:7732" }
```

Now for the order payload,

```JSON
{
  "Comment1":"Relay required elements",
  "Time":"{{time}}",
  "Recipe":"#ATR #RSI #DCA",
  "Action":"Buy",
  "Exchange":"dsr,tester",
  "Account":"Sandbox,TestBox",
  "Market":"Spot",
  "USD":"1%",
  "Asset":"{{ticker}}",
  "Comment4":"Price used in limit orders as well as DSR",
  "Price":"{{close}}",
  "Comment2":"DSR required elements in addition to above",
  "AvgProfit":"{{plot_0}}",
  "LProfit":"{{plot_1}}",
  "TCycles":"{{plot_2}}",
  "CBuys":"{{plot_3}}",
  "MBCycle":"{{plot_4}}",
  "TBuys":"{{plot_5}}",
  "Link":"https://www.tradingview.com/chart/lMQAJ6YU",
  "Identity":"YourIdentity"
}
```

## Force feeding payloads

Things go wrog once in a while, and subsequently, forced testing is required. This section details how to complete such testing. The first step in forced testing us saving a payload in pure text to a file. It can be anywhere, but I recomend a directory inder the `/home` directory,

```BASH
mkdir /home/Testing
cd /home/Testing
```

Now using **mcedit**, **nano**, or some other **PLAIN TEXT EDITOR**, save your payload to a file, ie, ***testmsg*** or ***dsrmsg***.

Lets start with the tester.

## Next steps

After you have done all the tests and checks, the next steps will be [setting up live tading](https://github.com/rapmd73/JackrabbitRelay/wiki/Step-by-step-guide-to-live-trading-with-TradingView).