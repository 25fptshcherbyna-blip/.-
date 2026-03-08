# SMI Trading Platform – PRD

## Original Problem Statement
Full-stack SMI (Supreme Market Intelligence) Trading Platform in Backtest Optimization Phase.
Goal: Achieve BTC Backtest Win Rate ≥ 65% and ETH Backtest Win Rate ≥ 65% before enabling auto-close or real trading.

## Architecture
- **Backend**: FastAPI (server.py), MongoDB, ~6160 lines
- **Frontend**: React, Tailwind CSS, multiple pages (Dashboard, Backtest, Trading, Technical, etc.)
- **Data**: Real-time Binance US API (klines, orderbook, ticker)
- **Strategy Engine**: Supreme Verdict + Composite Score + Partial TP backtesting

## Core Strategy (Backtesting Phase)
**Trade Structure:**
- SL = 1 ATR
- TP1 = 1 ATR → close 50% | SL moves to breakeven
- TP2 = 2.5 ATR → close remaining 50%

**Entry Filters (all must pass):**
- EMA200 hard filter: long only if price > EMA200, short only if price < EMA200
- ADX ≥ 25 (trend strength)
- Volume ≥ 1.2× 20-candle average
- RSI: avoid longs RSI>70, avoid shorts RSI<30
- EMA trend: EMA20 > EMA50 + price > EMA20 for long

## What's Been Implemented (March 2026)

### Backend Optimization Engine
- **55 strategy configurations** tested per run (25 partial TP + 30 full TP)
- **ADX threshold raised to 25** (from 20) for stronger trend filtering
- **Auto-startup optimization**: runs 60s after app start for BTC+ETH
- **Periodic optimization**: every 45 minutes, BTC+ETH only
- **optimization_cache**: tracks is_running, run_count, last_run, best_configs
- **OPTIMIZATION_SYMBOLS = ["BTCUSDT", "ETHUSDT"]** (phase 1 focus)

### New API Endpoints
- `GET /api/analytics/optimization-report` – full report: WR, PF, EV, DD, best config, target status
- `POST /api/analytics/run-optimization-now` – trigger manual optimization (background)
- `POST /api/analytics/backtest-optimize` – now defaults to BTC+ETH only

### Frontend Changes
- **New OptimizationReport component** (`/app/frontend/src/components/OptimizationReport.jsx`)
  - Shows BTC/ETH win rates, profit factor, max drawdown, EV/trade
  - Best config parameters (SL mult, TP mult, signal threshold, mode)
  - Win rate progress bar → 65% target
  - "Run Optimizer" button
  - Phase tracking: PENDING → OPTIMIZING → MONITORING → TARGET_REACHED
- **Dashboard page**: OptimizationReport panel added at bottom (replaced old BacktestWinRates widget)
- **Backtest page**: OptimizationReport panel added at top

## Current Backtest Results (as of March 8, 2026)
| Symbol | Win Rate | Profit Factor | Max DD | EV/Trade | Trades | Best Config |
|--------|----------|---------------|--------|----------|--------|-------------|
| BTC    | 58.8%    | 1.79          | 0.8%   | $4.34    | 17     | Partial SL1.5 TP3.75 sig4.5 |
| ETH    | 60.0%    | 3.40          | 0.1%   | $8.19    | 5      | Partial SL1.0 TP2.5 sig3.5+PB |

**Target:** WR ≥ 65%, PF ≥ 1.7, DD < 20%  
**Status:** MONITORING – optimizer continues to run every 45 minutes

## Safety Rules (DO NOT CHANGE)
- Auto-close: DISABLED (advisory mode only)
- Real trading: NOT ENABLED
- These cannot be enabled until WR ≥ 65% target is confirmed

## Prioritized Backlog (P0/P1/P2)

### P0 – Optimization (Current Phase)
- [x] Partial TP strategy (TP1=1ATR, TP2=2.5ATR, BE after TP1)
- [x] 55 strategy configurations
- [x] ADX≥25 filter
- [x] Volume + EMA200 + RSI filters
- [x] Auto-startup + periodic optimization
- [x] Optimization Report panel
- [ ] Reach BTC ≥ 65% win rate
- [ ] Reach ETH ≥ 65% win rate

### P1 – Post-Target
- [ ] Enable advisory auto-close when targets are met
- [ ] Extend optimization to SOL + BNB
- [ ] Add strategy drift detection alerts

### P2 – Future
- [ ] Real trading integration
- [ ] ML signal enhancement
- [ ] Multi-timeframe optimization
