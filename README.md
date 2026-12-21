# DTD gold bot (paper only)

PAPER TRADING ONLY. No real money, no orders, no API keys. Not financial advice.

This is a fork of the DTD 4h trend bot that trades gold (XAU/USDT perpetual on MEXC, public market data). The rules are unchanged from the crypto version: 4-hour candles, trend breakout, stop 3x ATR, target 6x ATR, stop moves to break-even halfway to target, fee 0.16% round trip, funding estimated from funding rates.

The rules were built and tested on crypto. They have NOT been tested on gold, so this is a forward test: it starts from the latest closed candle and records every trade here, wins and losses.

## Results
See `data/summary.txt` and `data/trend4h_paper_trades.csv` (updated automatically about every 4 hours; GitHub may delay runs).

## Limits (read these)
- Gold is one market, so trades will be few. A small sample says very little.
- Paper results are better than real ones: real orders fill later and worse.
- Past results say nothing about the future.
