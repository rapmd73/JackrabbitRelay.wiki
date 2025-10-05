# Jackrabbit Relay Technical Analysis Library

## Overview

The Jackrabbit Relay Technical Analysis (JRR TA) library is a powerful tool designed for traders and developers looking to perform technical analysis on financial markets. This Python library provides a comprehensive set of features for analyzing price movements, calculating various indicators, and managing historical data. With its user-friendly interface and extensive functionality, JRR TA simplifies the process of implementing technical strategies in trading applications.

## Features

### Core Functionality
At its core, the JRR TA library allows users to connect to different exchanges and retrieve market data efficiently. It supports multiple assets and timeframes, enabling traders to analyze historical price movements alongside real-time data. The library implements a rolling window mechanism that maintains a fixed-size dataset for analysis, ensuring that users can focus on the most relevant information without being overwhelmed by excessive historical data.

### Technical Indicators
The library includes an extensive collection of built-in technical indicators commonly used in trading strategies. These include:

- **Moving Averages**: Simple Moving Average (SMA), Exponential Moving Average (EMA), Weighted Moving Average (WMA), Hull Moving Average (HMA), Jurik Moving Average (JMA).
- **Momentum Indicators**: Rate of Change (ROC), Momentum.
- **Volatility Indicators**: Average True Range (ATR), Bollinger Bands.
- **Trend Indicators**: ADX, MACD.
- **Oscillators**: RSI, Stochastic Oscillator.
- **Candlestick Patterns**: Various patterns such as Doji, Hammer, Engulfing patterns are also supported.

These indicators can be easily integrated into trading algorithms to help identify potential buy or sell signals based on market conditions.

### Data Management
One of the standout features of the JRR TA library is its ability to manage OHLCV (Open, High, Low, Close, Volume) data effectively. Users can read OHLCV data from files or fetch it directly from exchanges using the Jackrabbit Relay API. The rolling window approach ensures that only relevant recent data is maintained while older entries are discarded automatically.

### Customization
The JRR TA library offers flexibility through customizable parameters for each indicator calculation. Traders can adjust settings such as periods and thresholds according to their specific strategies or preferences. This adaptability makes it suitable for both novice traders looking for straightforward implementations and experienced developers seeking advanced analytical capabilities.

## Usage

Here’s a simple example:

```python
#!/usr/bin/env python3
# -*- coding: utf-8 -*-

import sys
sys.path.append('/home/GitHub/JackrabbitRelay/Base/Library')
import os
import math
import json
import datetime
import time

import JackrabbitRelay as JRR
import JRRtechnical as jrTA

def main():
    ta=jrTA.TechnicalAnalysis('kraken','MAIN','ADA/USD','1m',197)
    ohlcv=ta.ReadOHLCV('ADAUSD.txt')

    SlowLength=197

    Opening=1
    HighIDX=2
    LowIDX=3
    Closing=4
    Volume=5

    for slice in ohlcv:
        ta.Rolling(slice)

        # Create an EMA, column 6
        emaIDX=6
        ta.EMA(Closing,SlowLength)

        # Create a Bollingers Band using a previous EMA, upper boundary will be
        # column 7, lower boundary will be collumn 8

        bbU=7
        bbL=8
        ta.BollingerBands(emaIDX,20,7)

        ta.Display(-1)

if __name__=='__main__':
    main()
```

From here you can utilize various methods provided by this class to perform analyses like retrieving OHLCV data or calculating indicators like SMA or RSI.

## Conclusion

The Jackrabbit Relay Technical Analysis Library is an essential resource for anyone involved in quantitative trading or algorithmic strategy development within financial markets. Its robust architecture combined with an array of technical tools empowers users to make informed decisions based on comprehensive market analyses while maintaining ease-of-use through its intuitive design principles. Whether you are developing new trading algorithms or enhancing existing ones with reliable analytical capabilities—this library serves as a valuable addition to your toolkit in navigating complex market dynamics effectively.
