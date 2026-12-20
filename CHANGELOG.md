# Changelog

## 2.12.0 (2026-12-20)

- Replaced the zone-context filter adapted from a third-party script. Context now uses the indicator's own EMA trend and the side of the 4/8 pivot.
- BOS / CHoCH now waits for the candle to close, so a break can no longer appear and then vanish.
- Fixed: structure direction was only tracked while "Show BOS / CHoCH" was switched on.
- Level labels now sit above their line instead of being crossed out by it.
- Added license and attribution notices.

Compared with v2.11.3 on 15,000 XAUUSD M15 candles (PineTS): all 28 supply/demand test series and the grid are identical. Confluence scores and FVG selection differ, because they use the new filter; zones scored 3/3 went from 108 to 88 of 389.

## Earlier versions

Notes carried over from the v2.11.3 source header:

```text
CHART-ONLY EDITION
- Preserves v2.9 frame modes, Murrey levels, rejection statistics, setup filters, structure and S/D zones.
- Adds causal sweep-reclaim and breakout-acceptance classification with forward outcome statistics.
- Acceptance continuation is measured from the confirmation close; failure requires a close back across the Murrey level.
- No strategy() declaration, no broker-emulator orders, no shadow backtest, no Strategy Tester report.
- Signals are visual candidates; their plotted entry/SL/TP are planned levels, not actual fills.
Murrey Math Visual v2.11.2
v2.11.2: S&D lifecycle is updated before candidate admission; optional counters expose the admission funnel.
Retains the tested 1.30 ATR departure setting; other structural thresholds and overlap policy remain unchanged.
v2.11.1: compact zone / Murrey labels, POI-first visual hierarchy, and chart-first structure defaults.
Visual-only refinement: Murrey calculations, S&D detection, confluence, alerts, and FVG logic are unchanged.
v2.10.1: cleaner chart-first defaults, nearest fresh S&D display, and classic three-candle FVG boxes.
v2.10: Reaction Intelligence — confirmed sweep-reclaim and breakout-acceptance events with forward outcome stats.
v2.10.3: correct leg-in classification, moderate S&D continuation screening, true nearest-zone distance, and visible tested POIs.
v2.10.2: quality-screen FVG using adaptive trend, ADX, confirmed HTF EMA50, and Murrey key-level confluence.
v2.8 visual edition: same Murrey grid and setup filters; no broker-emulator orders or Strategy Tester.
 - Every Murrey line is labelled again: level, name, price and rejection % (approach-aware), nearest up/down brighter.
 - Reference-style palette (blue 0/8-4/8-8/8, red 2/8-6/8-+-2/8, green 3/8-5/8-+-3/8, grey 1/8-7/8-+-1/8); +-3/8 added (visual only).
 - Cleaner high-contrast palette and compact chart-first defaults.
v2.9: optional source-timeframe Anchored / Hybrid frame management, escape re-anchor, and prior-frame archive.
 - Rolling remains the default to preserve the v2.8 level series; Anchored/Hybrid are opt-in experiments.
 - Historical frames are archived as faint, finite segments; active grid and signal logic stay independent.
 - S&D rebuilt: real DBR / RBR / RBD / DBD classification (leg-in), impulsive departure (ATR), width cap,
   no overlapping duplicates, tested-visit counter, Murrey confluence tag, POI = nearest active zone on the relevant side of price, fresh or tested.
 - Structure made legible (the old 90-92% transparency made HH/LL/BOS effectively invisible); CHoCH highlighted.
 - Fix: crossover/crossunder for BOS are no longer evaluated inside a short-circuit expression.
 - Dashboard: nearest demand / supply with distance in ATR.
Murrey Math Visual v2.9 [Chart-only]
v2.6.6: S&D status tags anchored at zone origin; concise key-level Murrey labels remain on the right; minimalist palette retained; trade logic unchanged.
v2.6: display presets (Clean / Standard / Research / Custom), per-table switches, positions, text size, opacity,
      compact dashboard, shorter labels and key-level-only labels.
Original research strategy lineage: v2.5-v2.7
Research-only: a clean compile does not imply profitability.

v2.5 changes (on top of v2.4):
Pine Script port of the octave/anchor calculation used by EarnForex Murrey Math Line X.
Original algorithm lineage: Vladislav Goshkov (2004); EarnForex modifications (2024).
Reference source: https://github.com/EarnForex/Murrey-Math-Line-X  (Apache License 2.0)
Adaptation note: the fractal branch for prices above 250000 (-> 1,000,000) is NOT in the MQL4 reference.

v2.3 changes:
 - Grid defaults to 60m; rejection labels separate resolved R+B samples from neutral N samples.
 - Setups A and B are validated independently (stop, R:R); A has priority only if it passes.
 - Rejection candle: dominant wick, wick >= body, close position, and max penetration depth.
 - Probability engine rebuilt: stats per kind (touch / pin) x approach direction x ADX regime x level;
   neutral events are counted; pending events keyed by level price; Wilson 95% lower bound.
 - Optional DI+/DI- filter for the trend setup.
 NOTE: indicators (ATR, EMA, ADX, candles) run on the CHART timeframe; only the grid uses mmlTf.
```
