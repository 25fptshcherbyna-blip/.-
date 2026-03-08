# SMI Trading Platform – PRD

## Original Problem Statement
Full-stack SMI (Supreme Market Intelligence) Trading Platform in Backtest Optimization Phase.
Goal: Achieve BTC Backtest Win Rate ≥ 65% and ETH Backtest Win Rate ≥ 65% before enabling auto-close or real trading.

## Architecture
- **Backend**: FastAPI (server.py), MongoDB, ~6800+ lines
- **Frontend**: React, Tailwind CSS, multiple pages (Dashboard, Backtest, Trading, etc.)
- **Data**: Real-time Binance US API (klines, orderbook, ticker)
- **Strategy Engine**: Supreme Verdict + Composite Score + Partial TP backtesting

## Core Strategy (Backtesting Phase)
**Trade Structure:**
- SL = 1 ATR
- TP1 = 1 ATR → close 50% | SL moves to breakeven
- TP2 = up to 3.0 ATR → close remaining 50%

**Entry Filters (vary per config):**
- EMA200 hard filter: long only if price > EMA200, short only if price < EMA200
- ADX ≥ 20 (relaxed) or ≥ 25 (strict) – per config
- Volume ≥ 1.0× (relaxed) or 1.2× (strict) 20-candle average – per config
- RSI: avoid longs RSI>70, avoid shorts RSI<30
- EMA trend: EMA20 > EMA50 + price > EMA20 for long
- Signal threshold: 3.0, 3.5, or 4.0 – per config
- Price Momentum: +1.0 if 3 consecutive closes trend in signal direction
- ATR Expansion: +0.5 each direction if current ATR > 1.1× 20-period average
- MTF (optional): 4h EMA20 > EMA50 + price > EMA200 must align

## What's Been Implemented

### Backtesting Engine V3 (March 8, 2026)
- **284 strategy configurations** (127 relaxed + 127 strict + 30 MTF strict)
- **Three filter tiers**:
  - relaxed: ADX≥20, vol≥1.0× (more trades, lower selectivity)
  - strict: ADX≥25, vol≥1.2× (fewer but higher-quality trades)
  - mtf_strict: strict + 4h trend alignment (highest quality, fewest trades)
- **Walk-forward validation**: 70% training / 30% validation per symbol
- **250-trade minimum** (was 300) — allows strict configs to qualify
- **MTF 4h filter**: fetches 4h data separately, precomputes EMA trend, aligns per 1h candle
- **Signal enhancements**: Price Momentum (+1.0) + ATR Expansion (+0.5)
- **Vectorized precomputation O(n)**: both 1h and 4h indicators

### Signal Quality Analyzer
- New backend endpoint: `GET /api/analytics/signal-quality/{symbol}`
- Analyzes cached results by filter tier, signal threshold, mode, SL multiplier
- Returns top 10 configs by validation WR
- New `SignalQualityAnalyzer.jsx` component on Backtest page
- Interactive symbol selector (BTC/ETH), refresh button

### Optimization Report V3
- Shows BEST PER FILTER TIER section per symbol (relaxed, strict, mtf)
- Filter type badge on each symbol card
- Updated metadata: min_trades=250, signal_enhancements, filter_tiers

### Backend Endpoints
- `GET /api/analytics/optimization-report` — training + validation + group_bests per symbol
- `GET /api/analytics/signal-quality/{symbol}` — condition breakdown + top 10 configs
- `POST /api/analytics/run-optimization-now` — trigger V3 optimizer (background)
- `POST /api/analytics/backtest-optimize` — manual optimize (months=24)

## Current Backtest Results (as of March 8, 2026 – V3 Engine)
| Symbol | Train WR | Train T | Val WR | Val T | Filter    |
|--------|----------|---------|--------|-------|-----------|
| BTC    | 43.1%    | 290     | 50.4%  | 139   | relaxed   |
| BTC    | 46.1%    | 258     | 50.4%  | 103   | strict    |
| ETH    | 41.3%    | 344     | 51.7%  | 147   | relaxed   |
| ETH    | 39.0%    | 254     | 42.1%  | 108   | strict    |

**Target:** WR ≥ 65%, PF ≥ 1.7, DD < 20%  
**Status:** MONITORING – targets not yet met

**Key Signal Quality Findings (BTC)**:
- Partial TP mode consistently outperforms full TP (val WR 45% vs 33.6%)
- Signal threshold 3.5 optimal (avg val WR 37.6%)  
- Larger SL (2.2 ATR) best (val WR 42.8%) — fewer false stops
- ADX=25 (strict) slightly outperforms ADX=20 (38.8% vs 37.0%)

## Safety Rules (DO NOT CHANGE)
- Auto-close: DISABLED (advisory mode only)
- Real trading: NOT ENABLED

## Prioritized Backlog

### P0 – In Progress
- [x] Min trades lowered to 250 (strict configs now qualify)
- [x] Signal scoring: Price Momentum + ATR Expansion
- [x] MTF 4h filter (built but insufficient trades to qualify)
- [x] Filter type grouping: relaxed / strict / mtf_strict
- [x] Signal Quality Analyzer panel
- [ ] MTF configs need more trade frequency to pass 250 threshold
- [ ] Reach BTC ≥ 65% win rate with 250+ trades
- [ ] Reach ETH ≥ 65% win rate with 250+ trades

### P1 – Next
- [ ] Improve signal scoring to generate higher-quality trades
- [ ] Multi-timeframe: try 1h signals confirmed by daily EMA trend
- [ ] Expand to SOL and BNB once BTC/ETH targets met

### P2 – Future
- [ ] Enable advisory auto-close when targets are met
- [ ] Real trading integration
- [ ] ML signal enhancement
