# Testing TradingView connection

This file details the steps and configuration neccessary to test the connection between TradingView and Jackrabbot Relay.

## Testing method

Jackrabbit Relay provides both a TradingView script and place order program to facilitate testing.

In the Extras folder is the script that can be copied/pasted into TradingView's pine editor, ot you can use this link,

[Pine Script Signal Generator](https://www.tradingview.com/script/xBRGQTy0-Signal-generator/)

## Setup

Use the following or something similar for your TradingView alert message (any asset can be used and no actual trades will be placed),

```json
{ "Exchange":"tester","Market":"Spot","Account":"Sandbox","Action":"Buy","Asset":"AAVE/USD","Identity":"Your Identity" }
```

The **tester** exchange allow the tester place order program to be used. It simple logs the message in the Logs folder. Be sure to read the `/home/Jackrabbit2/Config/tester.cfg` file for more details.

After you have done all the tests and checks, the next steps will be [setting up live tading](https://github.com/rapmd73/JackrabbitRelay/wiki/Step-by-step-guide-to-live-trading-with-TradingView).