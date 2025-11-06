# Technical Analysis Indicators

This wiki page provides a detailed an alysis of the `TechnicalAnalysis` class from the `Technical-Analysis.py` script, a powerful tool designed for financial market analysis. This script is part of the Jackrabbit Relay project, an API endpoint for cryptocurrency and forex exchanges.

**Disclaimer:** The code is not multiprocessing or thread-safe.

## Class: TechnicalAnalysis

The `TechnicalAnalysis` class provides a comprehensive suite of tools for technical analysis of financial market data. It interfaces with the Jackrabbit Relay to fetch market data and applies a wide range of technical indicators and candlestick pattern recognition algorithms.

### Initialization

The class is initialized with the following parameters:

| Parameter | Type | Description |
| --- | --- | --- |
| `exchange` | `str` | The name of the exchange to connect to. |
| `account` | `str` | The account name on the exchange. |
| `asset` | `str` | The asset to be analyzed (e.g., 'BTC/USD'). |
| `timeframe` | `str` | The timeframe for the OHLCV data (e.g., '1h', '4h', '1d'). |
| `count` | `int` | The number of historical candles to fetch. The default is 5000. |
| `length` | `int` | The padding for display purposes. The default is 16. |
| `precision` | `int` | The numerical precision for display. The default is 8. |

### Data Handling Methods

These methods are responsible for managing the historical and live market data.

*   **`Load(fn=None, verbose=True)`**: Reloads the data matrix from a log file.
*   **`Rolling(slice=None)`**: Manages a rolling window of market data, adding new data slices and ensuring the window size is maintained.
*   **`UpdateOHLCVRolling(live=True)`**: Updates the rolling window with the latest OHLCV (Open, High, Low, Close, Volume) data.

### Data Retrieval Methods

These methods fetch data from the exchange via the Jackrabbit Relay.

*   **`GetOHLCV()`**: Retrieves historical OHLCV data.
*   **`GetTicker()`**: Fetches the latest ticker information for the specified asset.

### Synthetic Data Generation

For testing and simulation purposes, the class can generate synthetic market data.

*   **`GetSyntheticTicker(previous_ticker, deviation=0.0005)`**: Generates a synthetic forex ticker with realistic fluctuations.
*   **`MakeOHLCV(days=0, hours=0, minutes=0, seconds=60, synthetic=False)`**: Creates an OHLCV record from ticker data over a specified duration.

### Technical Indicators

The core of the `TechnicalAnalysis` class is its extensive library of technical indicators. These methods calculate various metrics that can be used to analyze market trends and volatility.

**Moving Averages:**

*   **`SMA(idx, period=17)`**: Simple Moving Average.
*   **`EMA(idx, period=17)`**: Exponential Moving Average.
*   **`WMA(idx, period=17)`**: Weighted Moving Average.
*   **`HMA(wmaIDX, wma2IDX, period=21)`**: Hull Moving Average.
*   **`VWMA(idx, vol_idx=5, period=20)`**: Volume Weighted Moving Average.
*   **`RMA(idx, period=14)`**: Wilder's Moving Average.
*   **`JMA(idx=4, period=14, phase=0, factor=0.45)`**: Jurik Moving Average.

**Oscillators and Trend Indicators:**

*   **`RSI(idx, period=14)`**: Relative Strength Index.
*   **`ADX(high_idx=2, low_idx=3, close_idx=4, period=14)`**: Average Directional Index.
*   **`MACD(idxFAST, idxSLOW, period=9, signal_func=None)`**: Moving Average Convergence Divergence.
*   **`ATR(high_idx=1, low_idx=2, close_idx=4, period=14, malen=14, smooth_func=None)`**: Average True Range.
*   **`Stochastic(high_idx, low_idx, close_idx, k_period=14, k_smooth=3, d_smooth=3, ma_func=None)`**: Stochastic Oscillator.
*   **`WilliamsR(high_idx, low_idx, close_idx, period=14)`**: Williams %R.
*   **`Momentum(colIDX, period=10)`**: Measures the rate of the rise or fall in stock prices.
*   **`RateOfChange(colIDX, period=10, absolute=False)`**: Rate of Change.
*   **`OBV(closeIDX=4, volumeIDX=5)`**: On-Balance Volume.
*   **`VolumePriceTrend(OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, VolIDX=5)`**: Volume Price Trend.
*   **`VWAP(OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, VolIDX=5)`**: Volume Weighted Average Price.
*   **`Vortex(OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, period=14)`**: Vortex Indicator.
*   **`Aroon(HighIDX=2, LowIDX=3, period=14)`**: Aroon Indicator.
*   **`IchimokuCloud(...)`**: A collection of indicators that show support and resistance levels, as well as momentum and trend direction.

**Other Indicators:**

*   **`BollingerBands(idx, period=20, stddev_mult=2)`**: Volatility bands placed above and below a moving average.
*   **`Volatility(CloseIDX=4, periods=14)`**: Calculates the statistical volatility of the asset.
*   **`Support(low_idx=3, period=14)`**: Identifies the support level based on recent lows.
*   **`Resistance(high_idx=2, period=14)`**: Identifies the resistance level based on recent highs.
*   **`PSAR(HighIDX=2, LowIDX=3, startAF=0.02, stepAF=0.02, maxAF=0.2)`**: Parabolic Stop and Reverse.

### Candlestick Patterns

The class also includes a comprehensive set of methods to detect various bullish and bearish candlestick patterns, which can indicate potential market reversals or continuations.

**Single Candle Patterns:**

*   `Doji`
*   `Hammer`
*   `InvertedHammer`
*   `SpinningTop`
*   `HangingMan`
*   `ShootingStar`
*   `BullishMarubozu`
*   `BearishMarubozu`
*   `HighWave`
*   `BullishBeltHold`
*   `BearishBeltHold`

**Dual Candle Patterns:**

*   `BullishEngulfing`
*   `BearishEngulfing`
*   `TweezerTops`
*   `TweezerBottoms`
*   `PiercingLine`
*   `DarkCloudCover`
*   `BullishHarami`
*   `BearishHarami`
*   `BullishHaramiCross`
*   `BearishHaramiCross`
*   `MatchingLow`
*   `BullishSeparatingLines`
*   `BearishSeparatingLines`
*   `BullishKicker`
*   `BearishKicker`

**Multi-Candle Patterns:**

*   `TriStarDoji`
*   `BullishMatHold3`
*   `BearishMatHold`
*   `BullishMatHold5`
*   `BearishMatHold5`
*   `BullishKickingByLength`
*   `BearishKickingByLength`

### Helper Methods

These utility methods assist with data formatting and display.

*   **`ts2date(timestamp)`**: Converts a Unix timestamp to a human-readable date string.
*   **`Win2Text(idx)`**: Formats a row of the data window for display.
*   **`Log(idx, end=0, purge=False)`**: Logs data from the window to a file.
*   **`Display(idx)`**: Prints a formatted row of data to the console.
*   **`GetSize()`**: Returns the number of rows in the data window.
*   **`GetRow(row)`**: Retrieves a specific row from the window.
*   **`LastRow()`**: A convenience method to get the last row.
*   **`AddColumn(value)`**: Adds a new data column to the latest entry in the window.
