# SMI Trading Platform – PRD

## Original Problem Statement
Full-stack SMI (Supreme Market Intelligence) Trading Platform in Backtest Optimization Phase.
Goal: Maximize Total P/L with Win Rate ≥ 50% stability gate (V4). Long-term target: BTC/ETH WR ≥ 65%.

## Architecture
- **Backend**: FastAPI (server.py), MongoDB, ~6800+ lines
- **Frontend**: React, Tailwind CSS, multiple pages (Dashboard, Backtest, Trading, etc.)
- **Data**: Real-time Binance US API (klines, orderbook, ticker)
- **Strategy Engine**: Supreme Verdict + Composite Score + Partial TP backtesting

## Core Strategy (Backtesting Phase)
**Trade Structure:**
- SL = 1 ATR
- TP1 = 1 ATR → close 50% | SL moves to breakeven
- TP2 = 1.5–3.5 ATR → close remaining 50% (V4 granular grid)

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

### Backtesting Engine V4 – P/L-Focused (March 8, 2026)
- **378 strategy configurations** (163 relaxed + 163 strict + 52 mtf_strict)
- **Expanded TP grid**: 1.5, 2.0, 2.5, 3.0, 3.5 ATR for partial TP (was up to 3.0 ATR)
- **V4 Selection Logic**: WR ≥ 50% stability gate → rank by highest total P/L
- **MTF threshold lowered to 150**: MTF configs now qualify (was 250, same as others)
- **total_pl + val_total_pl fields**: added to all result dicts
- **All endpoints updated**: /api/analytics/optimization-report + signal-quality return total_pl

### Backtesting Engine V3 (March 8, 2026)
- **284 strategy configurations** (127 relaxed + 127 strict + 30 MTF strict)
- **Three filter tiers**: relaxed / strict / mtf_strict
- **Walk-forward validation**: 70% training / 30% validation
- **Signal enhancements**: Price Momentum (+1.0) + ATR Expansion (+0.5)
- **Vectorized precomputation O(n)**

### Signal Quality Analyzer (V4 updated)
- `GET /api/analytics/signal-quality/{symbol}` returns avg_total_pl, best_total_pl per tier
- top10_by_val_wr includes total_pl and val_total_pl columns
- Frontend GroupCard shows Avg P/L row
- Frontend top-10 table shows P/L column

### Optimization Report V4
- 5-column training grid: WIN RATE, PROF.FACTOR, MAX DD, EV/TRADE, TOTAL P/L
- 5-column validation grid including TOTAL P/L
- Group bests (Relaxed/Strict/MTF) show P/L dollar amount
- MetricRow expanded with Train/Val Total P/L entries

### Backend Endpoints
- `GET /api/analytics/optimization-report` — V4: includes total_pl + val_total_pl
- `GET /api/analytics/signal-quality/{symbol}` — V4: avg_total_pl, best_total_pl in groups
- `POST /api/analytics/run-optimization-now` — triggers V4 optimizer (378 configs)
- `POST /api/analytics/backtest-optimize` — manual optimize (months=24)

## Current Backtest Results (V4 Engine, March 8, 2026)
| Symbol | Train WR | Train P/L | Val WR | Val P/L | Filter   | Notes |
|--------|----------|-----------|--------|---------|----------|-------|
| BTC    | 50.8%    | -$308.04  | 50.0%  | -$243.71| relaxed  | WR gate passed |
| BTC    | -        | -$246.29  | 54.8%  | +$17.61 | mtf_str  | Best val WR! |
| ETH    | 20.1%    | -$29.01   | 12.4%  | -$148.21| relaxed  | No WR≥50% configs |

**Key Finding:** BTC MTF config has val WR=54.8% and positive val P/L (+$17.61)
**Target:** WR ≥ 65%, PF ≥ 1.7, DD < 20%, Positive P/L
**Status:** MONITORING – targets not yet met; MTF showing promise

## Safety Rules (DO NOT CHANGE)
- Auto-close: DISABLED (advisory mode only)
- Real trading: NOT ENABLED

## Prioritized Backlog

### P0 – COMPLETED
- [x] Min trades lowered to 250 for relaxed/strict, 150 for mtf_strict
- [x] Partial TP grid expanded: 1.5, 2.0, 2.5, 3.0, 3.5 ATR
- [x] V4 selection: WR ≥ 50% gate → max total P/L
- [x] total_pl / val_total_pl in all result dicts + API responses
- [x] Frontend: TOTAL P/L column in Optimization Report (5-col grid)
- [x] Frontend: P/L column in Signal Quality Analyzer top-10 table
- [x] Fallback path (no cache) includes total_pl for consistency
- [ ] Reach BTC ≥ 65% win rate sustained over validation period
- [ ] Reach ETH ≥ 65% win rate sustained over validation period

### P1 – Next
- [ ] Expand optimization to SOL and BNB symbols
- [ ] Improve signal scoring to generate higher-quality trades
- [ ] Multi-timeframe: try 1h signals confirmed by daily EMA trend

### P2 – Future
- [ ] Advisory auto-close when WR ≥ 65% sustained
- [ ] Real trading integration
- [ ] ML signal enhancement
