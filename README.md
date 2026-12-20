# Murrey Math Visual

A chart-only TradingView indicator (Pine Script v6) that draws a Murrey Math grid with supply/demand zones, fair value gaps, and market structure. It was built for gold (XAUUSD).

It places no orders and is not a buy or sell signal.

## What it shows

- Murrey levels from -3/8 to +3/8, in rolling, anchored, or hybrid frames
- How often price rejected each level, with the sample counts
- Supply and demand zones, tracked from creation to retest and invalidation
- Fair value gaps, swing structure, and BOS / CHoCH on closed candles only
- A 0-3 confluence score. It describes context and is not a probability

## Does it have an edge?

Not proven. The supply/demand rule was tested separately on gold:

- Price moved in the favourable direction first in 51.4% of cases (95% interval: 47-56%), which is not distinguishable from a coin flip.
- An MT5 Strategy Tester run of 279 positions on broker tick data lost money, with a profit factor of 0.82.

These tests used the zone rules of v2.11.3, which v2.12.0 keeps unchanged.

## Install

Open the Pine Editor in TradingView, paste `Murrey_Math_Visual_v2.12.pine`, save, and add it to the chart.

## License

Mozilla Public License 2.0. The Murrey calculation is ported from EarnForex Murrey Math Line X (Apache License 2.0). See `NOTICE`.
