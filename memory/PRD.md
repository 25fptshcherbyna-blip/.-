# SMI Trading Platform – PRD

## Original Problem Statement
Full-stack SMI (Supreme Market Intelligence) Trading Platform in Backtest Optimization Phase.
Goal: Achieve BTC Backtest Win Rate ≥ 65% and ETH Backtest Win Rate ≥ 65% before enabling auto-close or real trading.

## Architecture
- **Backend**: FastAPI (server.py), MongoDB, ~6500+ lines
- **Frontend**: React, Tailwind CSS, multiple pages (Dashboard, Backtest, Trading, Technical, etc.)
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

## What's Been Implemented (March 2026)

### Backtesting Engine V2 (March 8, 2026)
- **Paginated data fetch**: `fetch_binance_klines_paginated` fetches 24 months of 1h data
  (~17,533 candles = 18 API requests per symbol, 0.15s delay between requests)
- **Vectorized precomputation**: `precompute_indicators_vectorized` replaces O(n²) loop with O(n) pandas operations
  (~100ms for 17,533 candles vs minutes for the old approach)
- **254 strategy configurations** (vs 55 previously): SL 0.8-2.2 ATR, TP up to 3.0 ATR,
  both partial and full TP modes, 3 signal levels (3.0/3.5/4.0), 2 filter strictness levels
- **Walk-forward validation**: 70% training / 30% validation split per symbol
  - BTC: 12,273 training | 5,260 validation candles
  - ETH: 12,273 training | 5,260 validation candles
- **300-trade minimum** enforced on training set (discard configs with < 300 trades)
- **Walk-forward scoring**: combined score = 40% training + 60% validation (to penalize overfitting)
- **Strong criteria**: WR≥55% (train), WR≥50% (val), PF≥1.7, DD<20%

### Backend Optimization Engine
- **Auto-startup optimization**: runs 60s after app start for BTC+ETH
- **Periodic optimization**: every 45 minutes, BTC+ETH only
- **Manual trigger**: POST /api/analytics/run-optimization-now
- **optimization_cache**: tracks is_running, run_count, last_run, best_configs, all_results
- **OPTIMIZATION_SYMBOLS = ["BTCUSDT", "ETHUSDT"]** (phase 1 focus)
- Optimization speed: ~8 seconds per symbol (BTC+ETH in ~16s total)

### New API Endpoints
- `GET /api/analytics/optimization-report` – full report with training + validation metrics
- `POST /api/analytics/run-optimization-now` – trigger manual optimization (background)
- `POST /api/analytics/backtest-optimize` – now defaults to months=24

### Frontend Changes
- **OptimizationReport component** updated:
  - Shows TRAINING (70%) and VALIDATION (30%) sections with separate metrics
  - Displays per-config ADX min, vol mult settings
  - Shows "24mo data | Min 300+ trades | 70% train / 30% validation"
  - "from optimizer" source indicator

## Current Backtest Results (as of March 8, 2026 – V2 Engine)
| Symbol | Train WR | Train PF | Train DD | Train EV | Train T | Val WR | Val PF | Val T |
|--------|---------|----------|----------|----------|---------|--------|--------|-------|
| BTC    | 43.7%   | 0.81     | 3.8%     | -$1.15   | 302     | 50.7%  | 1.02   | 142   |
| ETH    | 40.8%   | 0.74     | 8.9%     | -$2.09   | 333     | 49.3%  | 1.04   | 146   |

**Target:** WR ≥ 65%, PF ≥ 1.7, DD < 20%  
**Status:** MONITORING – targets not yet met

**Key Finding (V2):** Only relaxed configs (ADX≥20, Vol≥1.0×, sig≥3.0) pass the 300-trade threshold.
Strict configs (ADX≥25, Vol≥1.2×, sig≥3.5/4.0) generate ~170 training trades over 24 months – below 300.
The previous 58.8% WR (BTC) was inflated by a tiny 17-trade sample from 90 days of data.

## Safety Rules (DO NOT CHANGE)
- Auto-close: DISABLED (advisory mode only)
- Real trading: NOT ENABLED
- These cannot be enabled until WR ≥ 65% target is confirmed with 300+ trades

## Prioritized Backlog (P0/P1/P2)

### P0 – Optimization (Current Phase)
- [x] Partial TP strategy (TP1=1ATR, TP2=up to 3ATR, BE after TP1)
- [x] 254 strategy configurations (SL 0.8-2.2, TP up to 3.0, mixed filters)
- [x] Walk-forward validation (70% train / 30% val)
- [x] 300-trade minimum filter
- [x] 24-month paginated data fetch (~17,533 candles)
- [x] O(n) vectorized precomputation
- [x] Optimization Report panel with train+val metrics
- [ ] Improve signal scoring to generate quality trades meeting 300+ threshold
- [ ] Reach BTC ≥ 65% win rate (statistical: 300+ trades)
- [ ] Reach ETH ≥ 65% win rate (statistical: 300+ trades)

### P1 – Signal Quality Improvement Options
- [ ] Option A: Lower minimum to 250 trades (allows strict configs to qualify)
- [ ] Option B: Improve signal scoring to generate more quality signals
- [ ] Option C: Add multi-timeframe confirmation filter
- [ ] Extend optimization to SOL + BNB once BTC/ETH targets met

### P2 – Future
- [ ] Enable advisory auto-close when targets are met
- [ ] Real trading integration
- [ ] ML signal enhancement
- [ ] Multi-timeframe optimization
