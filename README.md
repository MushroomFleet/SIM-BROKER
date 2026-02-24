# SIM-BROKER

A casual stock trading simulation game powered by **live S&P 500 market data**. Experience the rush of day-trading with zero financial risk — professional-grade candlestick charts, real-time ticker tapes, order books, and circuit breaker alerts, all running in your browser.

> **Disclaimer:** SIM-BROKER uses real market data for simulation purposes only. No real money is involved. This is not financial advice.

---

## Table of Contents

- [Features](#features)
- [Game Modes](#game-modes)
- [Screenshots](#screenshots)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
  - [1. Clone the Repository](#1-clone-the-repository)
  - [2. Install Dependencies](#2-install-dependencies)
  - [3. Get a Polygon.io API Key](#3-get-a-polygonio-api-key)
  - [4. Run the Dev Server](#4-run-the-dev-server)
  - [5. Configure Your API Key](#5-configure-your-api-key)
- [API Setup Guide](#api-setup-guide)
  - [Choosing a Plan](#choosing-a-plan)
  - [API Key Configuration](#api-key-configuration)
  - [Testing Your Connection](#testing-your-connection)
  - [What the API Provides](#what-the-api-provides)
  - [Rate Limits & Usage](#rate-limits--usage)
- [Building for Production](#building-for-production)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [License](#license)
- [Citation](#citation)

---

## Features

- **Live Market Data** — Real-time price ticks via WebSocket and historical OHLCV candles via REST from Polygon.io
- **Professional Candlestick Charts** — Powered by TradingView Lightweight Charts with multiple timeframes (1D, 1W, 1M, 3M, 1Y, 5Y)
- **Full S&P 500 Universe** — Trade any of the ~500 stocks in the index
- **Multiple Order Types** — Market, Limit, Stop, and Stop-Limit orders with Day/GTC duration
- **Real-Time Ticker Tape** — Scrolling marquee of top 30 stocks by market cap
- **Portfolio Tracking** — Positions, P&L, and performance vs. the S&P 500 benchmark
- **Market Mood System** — Dynamic visual atmosphere that shifts based on live market conditions (bull/bear/volatile)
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

## Prerequisites

- **Node.js** 18+ (recommended: 20+)
- **npm** 9+ (or pnpm / yarn)
- A **Polygon.io API key** (free tier available — see [API Setup Guide](#api-setup-guide))

---

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/MushroomFleet/SIM-BROKER-dev.git
cd SIM-BROKER-dev
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Get a Polygon.io API Key

SIM-BROKER requires a Polygon.io API key to fetch live market data. See the detailed [API Setup Guide](#api-setup-guide) below — the free tier works for getting started.

### 4. Run the Dev Server

```bash
npm run dev
```

This launches the Vite dev server. Open the URL shown in your terminal (typically `http://localhost:5173`).

### 5. Configure Your API Key

On first launch, you'll see the **Lobby** screen. Click the **gear icon** (Settings) in the header to open the Settings modal, then:

1. Paste your Polygon.io API key into the **API Key** field
2. Click **Save**
3. Click **Test Connection** to verify — you should see a green "Connected" confirmation
4. Close settings and select a game mode to start trading

---

## API Setup Guide

SIM-BROKER uses [Polygon.io](https://polygon.io) as its market data provider. Polygon supplies both **real-time WebSocket streams** (live price ticks) and a **REST API** (historical candles, snapshots, news).

### Choosing a Plan

| Feature | Free (Basic) | Starter ($29/mo) | Developer ($79/mo) |
|---------|:---:|:---:|:---:|
| Historical Aggregates (candles) | 5 calls/min | Unlimited | Unlimited |
| Stock Snapshots | Limited | Full | Full |
| Real-time WebSocket | 15-min delayed | Real-time | Real-time |
| News | Yes | Yes | Yes |

**For casual use**, the **free Basic plan** is sufficient — you'll get delayed WebSocket data and limited snapshot calls. Charts and portfolio tracking work fine with the free tier.

**For the full real-time experience**, the **Starter plan** ($29/mo) gives you live WebSocket ticks and unrestricted snapshot polling, which is what SIM-BROKER is designed for.

### Getting Your API Key

1. Go to [https://polygon.io](https://polygon.io) and create an account
2. After signing in, navigate to **Dashboard** > **API Keys**
3. Your default API key is shown — copy it
4. (Optional) Create a dedicated key named "SIM-BROKER" for easy management

### API Key Configuration

Your API key is entered directly in the app's **Settings modal** (gear icon in the header). It is stored in your browser's `localStorage` — it never leaves your machine and is not sent to any server other than Polygon.io's API endpoints.

There is no `.env` file required. The key lives entirely in the browser.

### Testing Your Connection

After saving your API key in Settings:

1. Click the **Test Connection** button
2. The app pings Polygon.io's ticker endpoint
3. You'll see either:
   - **Connected** (green checkmark) — you're good to go
   - **Failed** (red X) — double-check your key, or check if Polygon.io is experiencing downtime

### What the API Provides

| Data | Endpoint | Usage |
|------|----------|-------|
| **Real-time ticks** | WebSocket `wss://socket.polygon.io/stocks` | Live price updates for selected stocks |
| **Historical candles** | REST `/v2/aggs/ticker/{ticker}/range/...` | Chart data for all timeframes |
| **Stock snapshots** | REST `/v2/snapshot/locale/us/markets/stocks/tickers` | Current quotes, bid/ask, volume |
| **S&P 500 index** | REST (via SPY ETF proxy) | Index value displayed in header |
| **VIX** | REST (via VIXY ETF proxy) | Volatility index for mood system |
| **News** | REST `/v2/reference/news` | Stock-specific headline feed |

### Rate Limits & Usage

- **Free tier**: 5 API calls per minute. The app's snapshot polling (every 5 seconds) will hit this limit — you may see intermittent data gaps. Consider reducing the poll interval by modifying the source, or upgrade to Starter.
- **Starter/Developer**: Effectively unlimited for SIM-BROKER's usage patterns.
- **WebSocket**: One concurrent connection per API key. The app maintains a single connection and subscribes to trade + quote channels for visible stocks.

### Market Hours

SIM-BROKER is aware of NYSE trading hours:
- **Regular session**: 9:30 AM – 4:00 PM Eastern Time, Monday–Friday
- **Half days**: Early close at 1:00 PM ET (day before certain holidays)
- **Holidays**: NYSE holidays are built into the app
- **Outside market hours**: Charts display last-known data, order execution is paused (except Free Play limit/stop orders, which queue for next open)
- **Speed Round**: Works anytime — it replays the previous trading day's data

---

## Building for Production

```bash
npm run build
```

Output is written to the `dist/` directory. Serve it with any static file server:

```bash
npm run preview
```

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
    │   ├── settingsStore.ts              # API key, preferences
    │   └── leaderboardStore.ts           # Daily/speed round scores
    ├── services/                         # External integrations
    │   ├── polygonREST.ts                # REST API client
    │   ├── polygonWS.ts                  # WebSocket client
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

1. **On launch**, the app checks for a stored API key. If found, it connects to Polygon.io via WebSocket for real-time trade/quote ticks and starts REST polling for market snapshots every 5 seconds.

2. **Market status** is evaluated against NYSE trading hours (including holidays and half-days). The header displays the current status: OPEN, CLOSED, HALTED, or HALF DAY.

3. **Selecting a stock** (via sidebar search, sector list, watchlist, or ticker tape) loads its candlestick chart and snapshot data. The chart supports 6 timeframes, each fetching the appropriate candle resolution from the API.

4. **Placing orders** is done through the Order Panel below the chart. Market orders fill instantly at the bid/ask midpoint; limit, stop, and stop-limit orders queue as pending and fill automatically when price conditions are met.

5. **Portfolio state** (cash, positions, orders, watchlist) is persisted in `localStorage` via Zustand's persist middleware. No backend server is needed.

6. **The Market Mood System** dynamically adjusts the app's visual atmosphere based on S&P 500 performance and VIX levels — green accents on bull days, red on bear days, amber warnings during volatile sessions.

7. **Circuit breakers** are monitored continuously. If the S&P 500 drops -7%, -13%, or -20% from the prior close, trading is halted with an authentic MWCB banner and countdown timer.

---

## Citation

### Academic Citation

If you use this codebase in your research or project, please cite:

```bibtex
@software{sim_broker,
  title = {SIM-BROKER: Casual Stock Trading Simulation Game},
  author = {Drift Johnson},
  year = {2025},
  url = {https://github.com/MushroomFleet/SIM-BROKER-dev},
  version = {1.0.0}
}
```

### Donate:

[![Ko-Fi](https://cdn.ko-fi.com/cdn/kofi3.png?v=3)](https://ko-fi.com/driftjohnson)
