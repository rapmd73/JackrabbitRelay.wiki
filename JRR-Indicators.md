# Technical Analysis Indicators

## CandleCounter(self, idx, target_value, reset_count) 

The CandleCounter is a function designed to monitor a specific event over a series of data points, referred to as "candles," which are often used in financial analysis. When the function is called, it first checks if there is any data available; if not, it adds a placeholder and exits. It then retrieves the most recent data point and attempts to access a particular value within that point. If successful, it looks at the previous count from the last recorded data point to determine how many more candles should be tracked. If the current value matches a predefined target, it resets this count to a specified number; otherwise, it decrements the count until it reaches zero. Finally, this updated count is added back into the dataset for future reference.

| Trigger (-1) | Counter |
| --: | --: |
| -1.00000000 | 10.00000000 |
|  0.00000000 |  9.00000000 |
|  1.00000000 |  8.00000000 |
|  0.00000000 |  7.00000000 |
|  0.00000000 |  6.00000000 |
|  0.00000000 |  5.00000000 |
|  0.00000000 |  4.00000000 |





ts2date(self,timestamp)
Win2Text(self,idx)
Log(self,idx,end=0,purge=False)
Display(self,idx)
GetSize(self)
GetRow(self,row)
LastRow(self)
AddColumn(self,value)
Load(self,fn=None,verbose=True)
Rolling(self,slice=None)
UpdateOHLCVRolling(self,live=True)
ReadOHLCV(self,fn)
GetOHLCV(self)
GetTicker(self)
GetSyntheticTicker(self,previous_ticker,deviation=0.0005)
MakeOHLCV(self,days=0,hours=0,minutes=0,seconds=60,synthetic=False)



| Cross(self,idx1,idx2) | 2 columns (fast/slow | **2 columns**, distance between the 2 columns, Cross over/under |
| SMA(self,idx,period=17) | Closing (4) is a common index | 1 column, the simple moving average |
| EMA(self,idx,period=17) | Closing (4) is a common index | 1 column, the exponential moving average |
| WMA(self,idx,period=17) | Closing (4) is a common index | 1 column, the weighted moving average |
| VWMA(self,idx,period=17) | Closing (4) is a common index | 1 column, the volume weighted moving average |
RMA(self, idx, period=14)
HMA(self, wmaIDX, wma2IDX, period=21)
ZeroLag(self, idx, period=17)
SineWeight(self, idx, period=17)
JMA(self, idx=4, period=14, phase=0, factor=0.45)
RSI(self, idx, period=14)
ADX(self, high_idx=2, low_idx=3, close_idx=4, period=14)
BollingerBands(self, idx, period=20, stddev_mult=2)
MACD(self, idxFAST, idxSLOW, period=9, signal_func=None)
ATR(self, high_idx=1, low_idx=2, close_idx=4, period=14, malen=14, smooth_func=None)
Stochastic(self, high_idx, low_idx, close_idx, k_period=14, k_smooth=3, d_smooth=3, ma_func=None)
WilliamsR(self, high_idx, low_idx, close_idx, period=14)
Volatility(self, CloseIDX=4, periods=14)
Support(self, low_idx=3, period=14)
Resistance(self, high_idx=2, period=14)
PSAR(self, HighIDX=2, LowIDX=3, startAF=0.02, stepAF=0.02, maxAF=0.2)
Momentum(self, colIDX, period=10)
RateOfChange(self, colIDX, period=10,absolute=False)
OBV(self, closeIDX=4, volumeIDX=5)
VolumePriceTrend(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, VolIDX=5)
VWAP(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, VolIDX=5)
Vortex(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, period=14)
Aroon(self, HighIDX=2, LowIDX=3, period=14)
IchimokuCloud(self, tenkan_idx, kijun_idx, senkouA_idx, senkouB_idx, chikou_idx, close_idx=4)

Doji(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4,threshold=0.1)
TriStarDoji(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4,threshold1=0.1,threshold2=0.1,threshold3=0.1)
Hammer(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4)
InvertedHammer(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4)
SpinningTop(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4)
HangingMan(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4)
ShootingStar(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4)
BullishMarubozu(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4,threshold=0.1)
BearishMarubozu(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4,threshold=0.1)
HighWave(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4,threshold=2)
BullishBeltHold(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4,threshold=0.1)
BearishBeltHold(self,OpenIDX=1,HighIDX=2,LowIDX=3,CloseIDX=4,threshold=0.1)
BullishEngulfing(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4)
BearishEngulfing(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4)
TweezerTops(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
TweezerBottoms(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
PiercingLine(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4)
DarkCloudCover(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4)
BullishHarami(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4)
BearishHarami(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4)
BullishHaramiCross(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BearishHaramiCross(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
MatchingLow(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BullishMatHold3(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BearishMatHold(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BullishMatHold5(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BearishMatHold5(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BullishKickingByLength(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BearishKickingByLength(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BullishSeparatingLines(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BearishSeparatingLines(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4, tol=0.001)
BullishKicker(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4)
BearishKicker(self, OpenIDX=1, HighIDX=2, LowIDX=3, CloseIDX=4)
