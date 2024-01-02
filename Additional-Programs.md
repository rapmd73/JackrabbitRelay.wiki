# Additional Support Programs

This section details the additional program in the Extras sub-directory and how to use them with examples.

## Charting a heatmap

Correlation and inverse correlation are two related concepts in trading that measure the degree of statistical
relationship between two or more assets.

Correlation refers to the degree to which the prices of two or more assets move in tandem with each other. When two
assets are positively correlated, they tend to move in the same direction at the same time, while assets with negative
correlation tend to move in opposite directions. For example, if the price of a stock and the price of a related
commodity such as oil are positively correlated, a rise in the price of oil would likely result in a rise in the price
of the stock. Conversely, if the price of a stock and the price of a related currency such as the US dollar are
negatively correlated, a rise in the value of the US dollar would likely result in a fall in the price of the stock.

Inverse correlation, on the other hand, refers to the degree to which the prices of two or more assets move in opposite
directions. When two assets are inversely correlated, they tend to move in opposite directions at the same time. For
example, if the price of a stock and the price of a related commodity such as gold are inversely correlated, a rise in
the price of gold would likely result in a fall in the price of the stock.

While correlation and inverse correlation are similar in that they both measure the degree of statistical relationship
between two or more assets, they differ in terms of the direction of the relationship. Correlation measures the degree
of relationship between assets that move in the same direction, while inverse correlation measures the degree of
relationship between assets that move in opposite directions.

Both concepts are important in trading because they can be used to identify patterns and relationships between different
assets in order to make more informed investment decisions. Traders use correlation and inverse correlation analysis to
assess the risk of their portfolios and to identify opportunities for diversification. For example, if a trader notices
that two assets in their portfolio are highly positively correlated, they may consider diversifying the portfolio by
adding assets that have low or negative correlation with the existing assets.

It's important to note that correlation and inverse correlation are not always constant and can change over time due to
various factors such as market conditions, economic events, and changes in investor sentiment. Therefore, it's important
for traders to regularly monitor the correlation and inverse correlation between assets in their portfolio and adjust
their strategies accordingly.

The below chart shows different Forex pairs on a normalized percentage change scale. Correlated pair will be those that
trend similar in price action, whereas inverse correlated pairs will be those that trend in opposite directions of each
other. For example, USD/TRY and EUR/TRY are highly correlated in price movement as they both move in the same direction
quite consistently. However, EUR/USD and USD/DKK are highly inverse correlated as price movement tend to move in
opposite directions quite consistently.

Hedging is an important risk management strategy that is commonly used by Forex traders to protect themselves against
potential losses. When trading Forex, there may be instances where traders cannot short an asset. In such cases, traders
can use correlation and inverse correlation to hedge their positions.

Correlation refers to the degree to which two assets move in the same direction. When two assets are positively
correlated, they move in the same direction. Conversely, when two assets are negatively correlated or inversely
correlated, they move in opposite directions.

In hedging, traders can use two different assets that are inversely correlated against each other as a hedge to help
mitigate risks. For example, if a trader is holding a long position in a currency pair that cannot be shorted, they can
look for another currency pair that is inversely correlated to it. By going long on the inversely correlated currency
pair, the trader can hedge their position and potentially reduce their overall risk exposure.

When hedging with correlation and inverse correlation, it's crucial to note that the relationship between the two assets
may vary over time. Thus, traders must consistently monitor the correlation between the assets and adjust their hedging
strategies as necessary. Utilizing correlation and inverse correlation not only helps mitigate risks but also holds the
potential for profits. As one asset's price drops, the second asset (inversely correlated) may increase, leading to
gains for the trader.

A heatmap displays the correlation or inverse correlstion of the basis of color. Correlated pairs will be above 0, with
an identical correlation resulting in 1 (bright green). Inverse correlated pairs will be completely opposite of each
other resulting is a -1 (bright red). 0 is considered neutral. Using your mouse, you can zoom in on section of the
heatmap to get a better view of each pair correlation. Clicking on the white space of the chart will bring up a menu in
the upper right corner that will all panning and zooming in/out of the heatmap.

### Running the program

```BASH
/home/JackrabbitRelay2/Extras/ChartHeatmap I oanda CherryBlossom
```

### Parameters

| Example | Description |
| :-: | :-- |
| I | Save an image of the chart. Using **H** will save an interactive HTML file. 
| oanda | The exchange to map. |
| CherryBlossom | The account name from the cfg file of the exchange. |

### Example

![Heatmap of all Oanda paits](https://github.com/rapmd73/JackrabbitRelay/blob/main/WikiImages/oanda.CherryBlossom.Heatmap.png)
