# SIM-BROKER

A casual stock trading simulation game built around the **S&P 500**. Experience the rush of day-trading with zero financial risk — professional-grade candlestick charts, real-time ticker tapes, order books, and circuit breaker alerts, all running in your browser.

**[Live Demo](https://scuffedepoch.com/SIM-BROKER/)**

> **Disclaimer:** SIM-BROKER is for simulation and entertainment purposes only. No real money is involved. This is not financial advice.

---

## Table of Contents

- [Features](#features)
- [Game Modes](#game-modes)
- [Data Modes](#data-modes)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [API Note](#api-note)
- [Citation](#citation)

---

## Features

- **Simulated Market Data** — Realistic price movements generated locally using geometric Brownian motion, with correlated market-wide drift and per-stock beta scaling
- **Live API Data (optional)** — Real-time price ticks via WebSocket and historical OHLCV candles via REST from Massive.com (formerly Polygon.io) — requires a paid subscription
- **Professional Candlestick Charts** — Powered by TradingView Lightweight Charts with multiple timeframes (1D, 1W, 1M, 3M, 1Y, 5Y)
- **Full S&P 500 Universe** — Trade any of the ~500 stocks in the index
- **Multiple Order Types** — Market, Limit, Stop, and Stop-Limit orders with Day/GTC duration
- **Real-Time Ticker Tape** — Scrolling marquee of top 30 stocks by market cap
- **Portfolio Tracking** — Positions, P&L, and performance vs. the S&P 500 benchmark
- **Market Mood System** — Dynamic visual atmosphere that shifts based on market conditions (bull/bear/volatile)
- **Circuit Breaker Simulation** — Authentic MWCB and LULD halt mechanics
- **Sector Filtering & Watchlists** — Browse stocks by GICS sector, maintain a personal watchlist
- **Technical Indicators** — MA, EMA, Bollinger Bands, RSI, MACD overlays
- **Persistent State** — Portfolio, orders, watchlist, and settings saved to localStorage
- **Dark Theme** — Terminal-inspired design with monospaced price displays

---

## Game Modes

### Free Play
Start with **$100,000** in virtual cash and trade at your own pace. Your portfolio persists across browser sessions indefinitely. No time pressure — the sandbox mode for exploring the market.

### Daily Challenge
Receive a fresh **$10,000** stake each trading day. Compete for the best single-session percentage return. Results are recorded on a rolling 30-day leaderboard with S&P 500 comparison.

### Speed Round
Get **$50,000** for a **5-minute timed session** with price data replaying at **10x speed** from the previous trading day. All positions are force-liquidated when the timer hits zero. Chase the high score.

---

## Data Modes

SIM-BROKER supports two data modes, toggled in the Settings modal:

### Simulated (default)
Generates realistic price movements entirely in the browser — **no API key or configuration needed**. Prices are seeded from real S&P 500 constituent data (EPS, P/E ratios, market cap, beta) and evolve using geometric Brownian motion with:

- Correlated market-wide drift so stocks move together realistically
- Per-stock volatility scaled by beta
- Bid/ask spreads inversely proportional to market cap
- Weighted S&P 500 index and derived VIX
- Synthetic historical candles for all chart timeframes

This is a barebones simulation placeholder — it provides playable price action for testing the full trading interface without any external dependencies.

### Live
Connects to Massive.com (formerly Polygon.io) for real market data via WebSocket and REST. Requires a **paid API subscription** ($199/mo) — see [API Note](#api-note).

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | React 19 + Vite 7 |
| Language | TypeScript 5.9 (strict mode) |
| Charting | TradingView Lightweight Charts v5 |
| State | Zustand v5 (with persist middleware) |
| Styling | Tailwind CSS v4 |
| HTTP | Axios |
| Date/Time | date-fns + date-fns-tz |
| Icons | Lucide React |

---

## Project Structure

```
sim-broker/
├── index.html
├── package.json
├── vite.config.ts
├── tsconfig.json
└── src/
    ├── main.tsx                          # React root mount
    ├── App.tsx                           # Root layout, global state init
    ├── types/                            # TypeScript interfaces
    │   ├── market.types.ts               # Prices, candles, quotes
    │   ├── portfolio.types.ts            # Positions, orders, fills
    │   ├── stock.types.ts                # Stock metadata, sectors
    │   └── game.types.ts                 # Game modes, leaderboard
    ├── data/                             # Static data
    │   ├── sp500Constituents.ts          # All ~500 S&P 500 stocks
    │   ├── nyseHolidays.ts              # NYSE holiday calendar
    │   └── sectorMap.ts                  # GICS sector mappings
    ├── store/                            # Zustand state stores
    │   ├── marketStore.ts                # Live prices, index, halt state
    │   ├── portfolioStore.ts             # Cash, positions, orders
    │   ├── uiStore.ts                    # Selected stock, active tab
    │   ├── settingsStore.ts              # Data mode, API key, preferences
    │   └── leaderboardStore.ts           # Daily/speed round scores
    ├── services/                         # Data & logic services
    │   ├── simulationEngine.ts           # GBM-based price simulation
    │   ├── simulationCandles.ts          # Synthetic OHLCV candle generation
    │   ├── polygonREST.ts                # REST API client (live mode)
    │   ├── polygonWS.ts                  # WebSocket client (live mode)
    │   ├── marketCalendar.ts             # Trading hours logic
    │   ├── orderEngine.ts                # Order matching & fills
    │   └── speedRoundEngine.ts           # 10x playback engine
    ├── hooks/                            # Custom React hooks
    │   ├── useMarketOpen.ts              # Market open/closed status
    │   ├── useTickPrice.ts               # Subscribe to price updates
    │   ├── usePortfolioValue.ts          # Computed portfolio value
    │   ├── useOrderFill.ts               # Auto-fill pending orders
    │   └── useSP500Benchmark.ts          # Portfolio vs. index
    ├── components/
    │   ├── Header/                       # App header bar
    │   ├── TickerTape/                   # Scrolling price marquee
    │   ├── Sidebar/                      # Search, sectors, watchlist
    │   ├── Chart/                        # Candlestick chart + indicators
    │   ├── OrderPanel/                   # Buy/sell order entry
    │   ├── RightPanel/                   # Portfolio, orders, news tabs
    │   ├── Lobby/                        # Mode selection screen
    │   ├── MoodOverlay/                  # Circuit breaker banners
    │   ├── Settings/                     # Settings modal
    │   └── shared/                       # Reusable UI components
    └── utils/                            # Helper functions
        ├── formatters.ts                 # Currency/percentage display
        ├── colorHelpers.ts               # Price change colors
        ├── etTime.ts                     # Eastern Time utilities
        └── circuitBreaker.ts             # MWCB threshold logic
```

---

## How It Works

1. **On launch**, the app defaults to **simulated mode**. The simulation engine seeds prices from real S&P 500 constituent data and generates price ticks every ~1.5 seconds using geometric Brownian motion. No configuration is needed.

2. **Market status** is set to OPEN in simulated mode. In live mode, it is evaluated against NYSE trading hours (including holidays and half-days).

3. **Selecting a stock** (via sidebar search, sector list, watchlist, or ticker tape) loads its candlestick chart. In simulated mode, synthetic candles are generated from the current simulated price; in live mode, historical candles are fetched from the API.

4. **Placing orders** is done through the Order Panel below the chart. Market orders fill instantly at the bid/ask midpoint; limit, stop, and stop-limit orders queue as pending and fill automatically when price conditions are met.

5. **Portfolio state** (cash, positions, orders, watchlist) is persisted in `localStorage` via Zustand's persist middleware. No backend server is needed.

6. **The Market Mood System** dynamically adjusts the app's visual atmosphere based on S&P 500 performance and VIX levels — green accents on bull days, red on bear days, amber warnings during volatile sessions.

7. **Circuit breakers** are monitored continuously. If the S&P 500 drops -7%, -13%, or -20% from the prior close, trading is halted with an authentic MWCB banner and countdown timer.

---

## API Note

SIM-BROKER was designed to use live market data from [Massive.com](https://massive.com) (formerly Polygon.io). However, the API endpoints required for real-time data (snapshots, WebSocket streams) are only available on their **paid plan at $199/month**. The free-tier key returns 403 errors on these endpoints.

Due to this cost, **live mode has not been fully tested**. The simulated data mode was added as a barebones placeholder so the app remains fully playable and demonstrable without any API subscription.

If you have a paid Massive.com API key, you can switch to live mode in **Settings** > **Data Source** and enter your key. The app will then use real-time WebSocket ticks and REST snapshots instead of simulated data.

---

## Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{sim_broker,
  title = {SIM-BROKER: Casual Stock Trading Simulation Game},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/SIM-BROKER},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
