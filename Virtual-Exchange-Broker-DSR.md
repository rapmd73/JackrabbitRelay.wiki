# DSR (Duplicate Signal Remover)

If you've spent any amount of time using TradingView on lower timeframes, you have become painfully aware of the propensity of duplicated or cached (common called misfired) signals. This is a serious issue that can and has cost many people significant money.

The DSR works to help solve that issue. While no system is 100% full proof, the DSR has had a year of testing and operational fortitude to prove it goes a long way of protect your investments from misfires.

The DSR was specifically built for Jackrabbit TV DCA and Analyzer modules.

Below is an example of the TradingView alert message.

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

**Important**: the exchange AND the account items must corespond with each other,

```json
{
  "Exchange":"dsr,kucoin",
  "Account":"Sandbox,MAIN",
}
```

In the above example, `dsr` uses account `Sandbox` while `kucoin` uses account `MAIN`. The order and count are exact between `Exchange` and `Account`. _ALL security layers are enforced at all times, even with virtual exchanges_.

**IMPORTANT**: When you use an exchange identity, you must create an account in the dsr.cfg that matches the exchange identity. As an example, if your exchange identity is _AlphaBravoTango_, then you must define an account entry that **MATCHES** exactly as _AlphaBravoTango_. If the idewntities don't match, the order will *NOT* be processed. This does *NOT* apply when everything uses the global identity, even though it must be present in the order payload.

Here is a breakdown of the above payload. All elements are required.

| Property Name | Description |
| :--- | :--- |
| `Time` | The date/time of this trade. Should be `{{time}}` |
| `Recipe` | This can be anything, buy should accurately represent the recipe you are using. It will be a key reference point for watching for duplicates |
| `Action` | Should be `buy`, `sell`, `close`, or `{{strategy.order.acrion}}` |
| `Exchange` | This is the exchange/broker list. You must have the exchange/broker to deliver the signals to AFTER the DSR |
| `Account` | The account to use from the exchange configuration file |
| `Market` | `Spot` or `Future` |
| `Asset` | `{{ticker}}` as TradingView will fill it in |
| `Price` | `{{close}}`, the current closing price at the time of the alert |
| `AvgProfit`| `{{plot_0}}`, Average Profits. These **MUST** be the exact TV macro used here. They will be filled in at the time of the alert |
| `LProfit` | `{{plot_1}}`, Last Profit |
| `TCycles` | `{{plot_2}}`, Completed trade cycles or sells |
| `CBuys` | `{{plot_3}}`,  Current number of buys for this trade cycle |
| `MBCycle` | `{{plot_4}}` | Maximum number of buys encountered **SO FAR** |
| `TBuys` | `{{plot_5}}`, Total buys |
| `Link` | The TradingView link to the chart |
| `Identity` | You identity for Relay. Required for version 2. |
| Regular Order message | All of the regular elements to complete a standard order |
