# SIM-BROKER

<!-- TINS Specification v1.0 -->
<!-- ZS:COMPLEXITY:HIGH -->
<!-- ZS:PRIORITY:HIGH -->
<!-- ZS:PLATFORM:WEB -->
<!-- ZS:LANGUAGE:TYPESCRIPT -->

---

## Description

SIM-BROKER is a casual stock trading simulation game built for the web using React, Vite, and TypeScript. It uses live, real-time market data from the S&P 500 to create an authentic day-trading experience with zero real financial risk. Players receive a virtual cash bankroll and compete against themselves — and the market — by buying and selling individual stocks from the S&P 500 universe during real NYSE trading hours.

The game is not a financial education tool; it is a **tension-driven casual game** that borrows the aesthetic language of real trading terminals — candlestick charts, ticker tapes, bid/ask spreads, order books, and circuit breaker alerts — to create an experience that feels genuinely high-stakes while remaining safe and approachable for anyone. The core emotional experience is the rush of watching a position move, the anxiety of a volatile session, and the satisfaction of beating the index.

The universe of tradeable assets is deliberately constrained to the **S&P 500 only** — no crypto, no options, no foreign stocks. This tight scope keeps the game focused and the data requirements tractable. All price data is sourced live from a market data API (Polygon.io recommended) via WebSocket for real-time ticks and REST for historical OHLCV candles. Portfolio state persists in `localStorage`. There is no backend server required for the base version.

---

## Functionality

### Game Modes

SIM-BROKER ships with three distinct game modes, selectable from the home/lobby screen:

#### 1. Free Play
- Player starts with **$100,000 virtual cash**
- Portfolio persists indefinitely in `localStorage` across browser sessions
- Player can trade any S&P 500 stock during live market hours (9:30 AM–4:00 PM ET, Mon–Fri)
- Outside market hours: chart browsing, portfolio review, and order planning are available; order execution is locked
- No time pressure; the long-form mode for players who want a persistent experience
- Portfolio resets only on explicit "Reset Portfolio" action (confirmation dialog required)

#### 2. Daily Challenge
- Player receives a fresh **$10,000 virtual stake** each calendar day; yesterday's stake/result is discarded
- A fixed set of **5 "featured stocks"** is highlighted for the day (curated by highest-volume movers from prior session)
- Player competes for the best single-session percentage return on a **daily leaderboard** (stored in `localStorage` as a rolling 30-day history)
- Session ends at 4:00 PM ET (market close); final P&L is locked and recorded
- Leaderboard shows: Rank, Date, Starting Balance, Ending Balance, Return %, vs. S&P 500 that day

#### 3. Speed Round
- Player receives **$50,000 virtual cash** for a **5-minute timed session**
- Price data runs at **10× speed** using the most recent session's 1-minute candle history played back fast-forward
- A countdown timer is prominently displayed; session ends when timer hits zero
- At session end, all open positions are force-liquidated at the last available price
- Score = final portfolio value; high scores stored in `localStorage` (top 10 all-time)
- Speed Round data is always the **previous completed trading day's** 1-minute candle data so it is always available regardless of current market hours

---

### Application Layout

The app is a single-page application with a persistent layout structure. No full-page navigation; all panels update in place.

```
+===========================================================================+
|  HEADER BAR                                                               |
|  [SIM-BROKER logo]  S&P500: 5,842.31 ▲+0.43%  VIX: 18.2  [clock ET]    |
|  [Market Status: OPEN / CLOSED / HALTED]          [Mode badge] [⚙ Reset] |
+===========================================================================+
|                                                                           |
| TICKER TAPE (scrolling, full width)                                       |
| AAPL 227.84 ▲+1.2%  MSFT 415.20 ▼-0.3%  NVDA 875.10 ▲+2.1% ...        |
|                                                                           |
+===========+======================+=====================================+  |
|           |                      |                                     |  |
| LEFT      |   CHART PANEL        |   RIGHT PANEL                       |  |
| SIDEBAR   |                      |                                     |  |
|           |  [Stock info bar]    |  [Tab: Portfolio | Orders | News]   |  |
| [Search]  |  TICKER: AAPL        |                                     |  |
|           |  $227.84 ▲+1.2%      |  PORTFOLIO TAB:                    |  |
| [Sector   |  O:225.10 H:229.40   |  Cash:       $74,320.00            |  |
|  Filter]  |  L:224.80 V:52.3M    |  Invested:   $25,680.00            |  |
|           |                      |  Total:      $100,420.00           |  |
| [Watchlist|  [Candlestick Chart] |  Today P&L:  +$420.00 (+0.42%)    |  |
|  list]    |  [Volume bars]       |  vs S&P:     +0.43% (matching)    |  |
|           |  [Indicator overlay] |                                     |  |
| [Movers   |                      |  [Positions table]                 |  |
|  list]    |  [Timeframe tabs]    |  AAPL  10sh  $227.84  +$123 +1.2% |  |
|           |  1D 1W 1M 3M 1Y 5Y  |  MSFT   5sh  $415.20   -$22 -0.3% |  |
|           |                      |                                     |  |
|           |  [ORDER PANEL]       |  ORDERS TAB:                       |  |
|           |  Buy / Sell toggle   |  [Active pending orders list]      |  |
|           |  Order type select   |                                     |  |
|           |  Shares input        |  NEWS TAB:                         |  |
|           |  Price input         |  [Headline feed for selected stock]|  |
|           |  [Preview] [Submit]  |                                     |  |
+===========+======================+=====================================+  |
```

**Responsive behavior:** On viewports below 1024px width, the left sidebar collapses to an icon rail. On viewports below 768px, the right panel moves below the chart panel and becomes a tab-switched bottom drawer.

---

### Header Bar

Always visible. Contains:

- **Logo:** "SIM-BROKER" wordmark (top-left)
- **S&P 500 live index value:** Pulled from API every 5 seconds during market hours. Format: `S&P500: 5,842.31 ▲+0.43%`. Color: green if positive, red if negative, grey if flat (within ±0.05%)
- **VIX value:** Pulled from API every 30 seconds. Format: `VIX: 18.2`. Color: green if <20, amber if 20–30, red if >30
- **ET Clock:** Live clock showing current Eastern Time, updating every second. Format: `HH:MM:SS ET`
- **Market Status Badge:**
  - `● OPEN` (green) — 9:30 AM–4:00 PM ET on a trading day
  - `● CLOSED` (grey) — outside market hours or holiday
  - `⬛ HALTED` (red, flashing) — during a circuit breaker event
  - `◑ HALF DAY` (amber) — half-day session active (closes 1:00 PM ET)
- **Mode Badge:** Current game mode displayed as a pill: `FREE PLAY`, `DAILY CHALLENGE`, or `SPEED ROUND`
- **Reset button (⚙):** Opens settings modal (portfolio reset, API key input, mode switching)
- **Speed Round timer:** Replaces VIX display during a Speed Round session. Format: `⏱ 04:23` countdown in red when under 60 seconds

---

### Ticker Tape

A horizontal scrolling marquee beneath the header, running continuously during market hours and pausing (frozen at last values) when market is closed.

- Displays the **top 30 S&P 500 stocks by market cap** by default
- Each entry: `TICKER  PRICE  ▲/▼CHANGE%` — green/red color-coded
- Ticker tape entries flash briefly white when a new price tick arrives
- Clicking a ticker in the tape loads that stock into the Chart Panel
- Scroll speed: 60px/second (constant, CSS animation)
- During a circuit breaker halt: ticker tape freezes and shows `⬛ MARKET HALTED — TRADING SUSPENDED` repeated across the full width in red on black

---

### Left Sidebar

Fixed width 280px. Three sections stacked vertically with independent scroll.

#### Search
- Full-text search input at top of sidebar
- Searches by ticker symbol or company name across all ~500 S&P 500 constituents
- Results appear as a dropdown list below the input (max 10 results)
- Each result shows: `TICKER — Company Name — Sector`
- Clicking a result loads the stock into the Chart Panel and closes the dropdown

#### Sector Filter
- Collapsible accordion list of all 11 GICS sectors
- Each sector shows sector name + approximate index weight percentage
- Clicking a sector expands it to show a list of member stocks sorted by index weight (descending)
- Each stock in the list: `TICKER  PRICE  CHANGE%`
- A small colored dot on each sector label indicates sector performance today: green (sector up), red (sector down), grey (flat)

#### Watchlist
- Player-managed list of stocks; add from Chart Panel via "Add to Watchlist" button (star icon)
- Maximum 20 stocks in watchlist
- Each row: `TICKER  PRICE  CHANGE%`; click to load in Chart Panel
- Right-click (or long-press mobile): context menu with "Remove from Watchlist"
- Watchlist persists in `localStorage`

#### Top Movers
- Below watchlist: read-only list of **5 biggest gainers** and **5 biggest losers** for the current session
- Updates every 60 seconds from API data
- Each row: `TICKER  PRICE  CHANGE%`
- Click to load in Chart Panel

---

### Chart Panel

The central dominant panel. Renders a professional-grade interactive candlestick chart for the currently selected stock using **TradingView Lightweight Charts** library.

#### Stock Info Bar (above chart)
Displays the following for the currently selected stock:
```
AAPL — Apple Inc.                          [★ Watchlist]  [Sector: Info Tech]
$227.84   ▲ +$2.74  (+1.22%)   after-hours: $228.10
O: 225.10   H: 229.40   L: 224.80   Prev Close: 225.10
Vol: 52.3M   Avg Vol: 61.2M   Rel Vol: 0.85×   52W: $164.08 – $237.23
P/E: 31.4   EPS: $7.26   Div Yield: 0.44%   Beta: 1.24   Mkt Cap: $3.41T
```

- **Price** is displayed large (28px bold); color updates green/red/grey based on day change
- **Price flashes** (brief 300ms white flash → settles to green/red) on each new tick
- If the stock is currently LULD-halted: a red `⬛ HALTED` badge replaces the live price field; shows countdown to expected resumption (5 minutes)
- After-hours price (if market closed or after 4 PM): shown in smaller text with `after-hours:` label

#### Candlestick Chart
- Uses TradingView Lightweight Charts `CandlestickSeries`
- OHLC candles rendered: green body = bullish (close > open), red body = bearish (close < open)
- Wicks show intraday high/low
- Volume bars rendered below the main chart in a sub-pane (green/red matching candle color)
- Crosshair enabled: hovering shows OHLCV tooltip for that candle
- Pinch-to-zoom and scroll-to-pan supported

#### Timeframe Tabs
Tabs directly below chart: `1D | 1W | 1M | 3M | 1Y | 5Y`

| Tab | Candle Period | Data Fetched From |
|-----|-------------|-------------------|
| 1D | 1-minute candles | Current/last session intraday |
| 1W | 1-hour candles | Last 5 trading days |
| 1M | Daily candles | Last 21 trading days |
| 3M | Daily candles | Last 63 trading days |
| 1Y | Weekly candles | Last 52 weeks |
| 5Y | Monthly candles | Last 60 months |

Default tab on first load: **1D**. Switching tabs triggers a REST API fetch; chart re-renders with new data.

#### Technical Indicators (overlay)
A "Indicators" button above the chart opens a dropdown checklist. Player can toggle on/off:

| Indicator | Default | Rendering |
|-----------|---------|-----------|
| MA 20 | ON | Blue line overlay on price chart |
| MA 50 | ON | Orange line overlay |
| MA 200 | OFF | Purple line overlay |
| EMA 12 | OFF | Cyan dashed line |
| Bollinger Bands (20, 2) | OFF | Blue band (fill + borders) around MA20 |
| RSI (14) | OFF | Separate sub-pane (0–100), red line at 70, green line at 30 |
| MACD (12, 26, 9) | OFF | Separate sub-pane: MACD line + signal line + histogram bars |
| Volume | ON (cannot disable) | Always shown in sub-pane |

Indicator settings persist in `localStorage`.

#### Earnings & Events Markers
- Earnings report dates fetched from news/calendar API and displayed as small gold diamond markers on the chart (on the candle that corresponds to that date)
- Hovering a marker shows tooltip: `Earnings Report — Q3 2024`
- Ex-dividend dates shown as small teal circle markers
- Hovering: `Ex-Dividend — $0.25/share`

---

### Order Panel

Rendered below the chart area. Only fully active when a stock is selected and market is open. Displays a warning banner ("Market Closed — Orders will queue for next open") when market is closed.

#### Layout
```
+---------------------------------------------------------------+
|  [BUY]  [SELL]   (toggle — BUY highlighted green by default) |
+---------------------------------------------------------------+
|  Order Type:   [▼ Market ▾]                                  |
|  Shares:       [ 10        ]   ~$2,278.40 estimated           |
|  Limit Price:  [          ]   (hidden for Market orders)      |
|  Stop Price:   [          ]   (hidden unless Stop type)       |
|  Duration:     ● Day  ○ GTC                                   |
|                                                               |
|  Bid: $227.82   Ask: $227.86   Spread: $0.04                 |
|                                                               |
|  Available Cash: $74,320.00                                   |
|  Cost of Order:  $2,278.60 (at ask)                          |
|  Remaining Cash: $72,041.40                                   |
|                                                               |
|  [PREVIEW ORDER]                                             |
+---------------------------------------------------------------+
```

#### Order Type Behaviors

**Market Order:**
- Price field hidden
- "Estimated cost" calculated at current ask (buy) or bid (sell)
- On submit: fills immediately at ask/bid midpoint at time of submission
- Confirmation toast: `Bought 10 shares AAPL @ $227.84`

**Limit Order:**
- Limit Price field shown; player enters target price
- Validation: buy limit must be ≤ current ask; sell limit must be ≥ current bid (warn but allow if player proceeds)
- Order queues in pending orders; checks against live price each tick
- Fill when: bid/ask crosses limit price
- Day orders expire at 4:00 PM ET if unfilled; GTC orders persist across sessions (max 30 days)

**Stop Order:**
- Stop Price field shown
- On buy stop: triggers market buy when ask ≥ stop price
- On sell stop (stop-loss): triggers market sell when bid ≤ stop price
- Once triggered, fills at next available price (may differ from stop price in fast markets)

**Stop-Limit Order:**
- Both Stop Price and Limit Price fields shown
- Stop triggers conversion to limit order; limit order then follows standard limit fill rules
- May not fill if market gaps through the limit price

#### Order Validation & Error States
- Submitting with 0 shares: `"Please enter a number of shares greater than zero"`
- Submitting a buy order exceeding available cash: `"Insufficient funds — reduce share count"`
- Submitting a sell order for more shares than held: `"You only hold X shares of TICKER"`
- Submitting any order when market is HALTED: `"Trading halted — your order will be queued for when trading resumes"`
- Submitting a GTC order with an expiry price that's unreachable (e.g., buy limit far above market): show a yellow advisory warning (not blocking)

#### Preview Modal
Clicking "PREVIEW ORDER" opens a confirmation modal before submission:
```
Confirm Order

Action:      BUY
Ticker:      AAPL — Apple Inc.
Shares:      10
Order Type:  Limit @ $226.00
Duration:    Day
Est. Cost:   $2,260.00
Cash After:  $72,060.00

[Cancel]    [Confirm & Submit]
```

---

### Right Panel — Tabs

Three tabs in the right panel: **Portfolio**, **Orders**, **News**

#### Portfolio Tab (default)

**Summary card at top:**
```
Total Value:    $100,420.00
Cash:            $74,320.00
Invested:        $26,100.00
Today's P&L:     +$420.00  (+0.42%)
All-Time P&L:    +$420.00  (+0.42%)
vs. S&P 500:     +0.43%  (underperforming by 0.01%)
```

**Benchmark comparison:** A small dual-line sparkline showing portfolio return % vs S&P 500 return % since the current session/mode started. Line colors: white for portfolio, amber for S&P 500.

**Positions Table:**

| Ticker | Shares | Avg Cost | Current | Mkt Value | P&L $ | P&L % | Day % |
|--------|--------|----------|---------|-----------|-------|-------|-------|
| AAPL | 10 | $224.87 | $227.84 | $2,278.40 | +$29.70 | +1.32% | +1.22% |
| MSFT | 5 | $416.32 | $415.20 | $2,076.00 | -$5.60 | -0.27% | -0.31% |

- Each row is clickable; clicking loads that stock into Chart Panel
- Current price cell flashes on each new tick for held positions
- P&L % column color: green if positive, red if negative
- Rows sorted by market value descending by default; header cells clickable to sort by that column
- If no positions held: displays centered message `"You have no open positions. Select a stock and place a buy order to get started."`

#### Orders Tab

Shows all pending (unfilled) orders and a history of filled/cancelled orders.

**Pending Orders Section:**
```
PENDING ORDERS (2)
AAPL   BUY   5sh   LIMIT @ $224.00   Day   [Cancel]
MSFT   SELL  3sh   STOP  @ $410.00   GTC   [Cancel]
```

- Cancel button immediately removes the order; no confirmation needed
- Cancelled orders move to history with status CANCELLED

**Order History Section (collapsible):**
```
ORDER HISTORY
✓ AAPL   BUY   10sh   MARKET   Filled @ $224.87   09:31:12
✗ TSLA   BUY    5sh   LIMIT $200.00   Cancelled
```

- History sorted newest-first
- Maximum 100 history entries retained in localStorage

#### News Tab

Displays financial news headlines for the currently selected stock, fetched from the market data API (Polygon.io or Finnhub news endpoint).

Each headline entry:
```
[Source Logo / Name]   time ago
Headline text goes here up to two lines before truncation...
[Read More ↗]
```

- Maximum 20 headlines shown
- "Read More" opens the source article in a new tab
- News refreshes every 5 minutes
- If no news available: `"No recent news for TICKER"`
- Market-wide news (not stock-specific) shown when no stock is selected, or accessible via a "Market News" button

---

### Market Mood System

A game-layer that dynamically changes the visual atmosphere of the app based on real S&P 500 index conditions. Evaluated every 30 seconds.

| Condition | Trigger | Visual Effect |
|-----------|---------|---------------|
| **Bull Day** | S&P 500 day change > +1% | Header accent color shifts green; ticker tape text brightens |
| **Bear Day** | S&P 500 day change < −1% | Header accent color shifts red; ticker tape text dims to amber |
| **Volatile** | VIX > 25 OR S&P 500 intraday swing > 2% | Amber "⚠ VOLATILE SESSION" pill appears in header |
| **Flat** | S&P 500 day change within ±0.3% | Muted grey accent; no indicators |
| **MWCB Level 1 or 2** | S&P drops −7% or −13% | Full-width red banner: `CIRCUIT BREAKER LEVEL X — TRADING HALTED — Resumes in MM:SS`; all order inputs disabled; countdown timer shown |
| **MWCB Level 3** | S&P drops −20% | Full-width red banner: `MARKET CLOSED — Circuit Breaker Level 3 Triggered — Trading suspended for the day`; app enters read-only mode |

The mood system affects **ambiance only** — it does not alter game mechanics beyond locking orders during a halt.

---

### Circuit Breaker Simulation

The app monitors the live S&P 500 index level continuously during market hours and compares it to the prior day's closing price.

**Monitoring logic (runs every 5 seconds):**
```
const pctChange = (currentSP500 - prevClose) / prevClose * 100;

if (!haltTriggered.level1 && pctChange <= -7 && currentTimeET < 15:25) {
  triggerHalt(level: 1, durationMinutes: 15)
}
if (!haltTriggered.level2 && pctChange <= -13 && currentTimeET < 15:25) {
  triggerHalt(level: 2, durationMinutes: 15)
}
if (pctChange <= -20) {
  triggerHalt(level: 3, durationMinutes: Infinity) // rest of day
}
```

During a halt:
- All order submission is blocked; "Submit" button becomes "Queued" with grey styling
- Queued orders (limit/stop that were pending pre-halt) remain; market orders submitted during halt are queued and execute at next available price after halt lifts
- Countdown timer shown in header
- After the halt duration expires: trading resumes, queued orders process, MWCB banner dismissed

Per-stock **LULD halts** are detected when the API returns a halt status for that ticker. When detected:
- Chart Panel shows red `⬛ HALTED` badge in stock info bar
- Order panel for that specific stock is disabled with message: `"AAPL is currently halted under LULD rules. Trading paused for 5 minutes."`
- Other stocks remain fully tradeable
- Badge clears when API halt status lifts

---

### Markets Closed State

When the current time is outside 9:30 AM–4:00 PM ET on a trading weekday, or it is a NYSE holiday:

- Market Status badge shows `● CLOSED`
- Order Panel shows banner: `"Markets are closed. Orders placed now will execute at next market open."`
- In Free Play mode: limit and stop orders can still be submitted and will queue for next open
- In Daily Challenge mode: no orders accepted outside market hours
- In Speed Round mode: Speed Round can be launched at any time (uses prior-day historical data)
- A "Next Open:" countdown timer is displayed in the settings modal and optionally inline in the order panel
- NYSE holiday list is hardcoded in the app for the current year and programmatically computed for future years using the standard US federal holiday offset rules

---

### Settings Modal (⚙)

Accessible from the header gear icon. Contains:

**API Configuration:**
- `Polygon.io API Key:` text input with masked display; saved to `localStorage`
- `Data Provider:` dropdown (Polygon.io | Finnhub | Alpha Vantage [15-min delayed])
- `[Test Connection]` button: pings the API and shows `✓ Connected` or `✗ Failed`

**Game Settings:**
- `Starting Balance (Free Play):` numeric input, default $100,000, min $1,000, max $10,000,000
- `[Reset Free Play Portfolio]` button: confirmation dialog `"Are you sure? This will erase all positions and order history."`
- `[Reset Speed Round Scores]` button

**Chart Settings:**
- `Default Timeframe:` dropdown (1D / 1W / 1M / 3M / 1Y / 5Y)
- `Chart Theme:` Dark / Light (default Dark)

**About:**
- Version number
- Link to grounding document disclaimer: *"SIM-BROKER uses real market data for simulation purposes only. No real money is involved. Not financial advice."*

---

## Technical Implementation

### Stack

```
Framework:      React 18 + Vite 5
Language:       TypeScript 5 (strict mode, no `any`)
Charting:       TradingView Lightweight Charts v4 (npm: lightweight-charts)
State:          Zustand v4 (with persist middleware for localStorage)
Styling:        Tailwind CSS v3 + CSS custom properties for theming
HTTP Client:    Axios (REST API calls for historical candle data)
WebSocket:      Native browser WebSocket API (Polygon.io stream)
Date/Time:      date-fns + date-fns-tz (for ET timezone handling)
Icons:          Lucide React
Build:          Vite (ESM, no SSR required)
Linting:        ESLint + Prettier
Testing:        Vitest + React Testing Library
```

### Project Directory Structure

```
sim-broker/
├── index.html
├── vite.config.ts
├── tailwind.config.ts
├── tsconfig.json
├── src/
│   ├── main.tsx                     # React root mount
│   ├── App.tsx                      # Root layout, router, global state init
│   ├── assets/                      # Static assets (logo SVG, fonts)
│   │
│   ├── components/
│   │   ├── Header/
│   │   │   ├── Header.tsx           # Full header bar
│   │   │   ├── MarketStatusBadge.tsx
│   │   │   ├── IndexDisplay.tsx     # S&P500 + VIX values
│   │   │   └── ETClock.tsx          # Live ET clock
│   │   │
│   │   ├── TickerTape/
│   │   │   └── TickerTape.tsx       # Scrolling marquee
│   │   │
│   │   ├── Sidebar/
│   │   │   ├── Sidebar.tsx          # Sidebar shell
│   │   │   ├── StockSearch.tsx      # Search input + dropdown
│   │   │   ├── SectorFilter.tsx     # Sector accordion list
│   │   │   ├── Watchlist.tsx        # Player watchlist
│   │   │   └── TopMovers.tsx        # Gainers / losers
│   │   │
│   │   ├── Chart/
│   │   │   ├── ChartPanel.tsx       # Chart container shell
│   │   │   ├── StockInfoBar.tsx     # OHLCV + fundamentals strip
│   │   │   ├── CandlestickChart.tsx # TradingView Lightweight Charts wrapper
│   │   │   ├── TimeframeTabs.tsx    # 1D/1W/1M/3M/1Y/5Y tab row
│   │   │   ├── IndicatorMenu.tsx    # Indicator toggle dropdown
│   │   │   └── ChartMarkers.tsx     # Earnings / dividend markers
│   │   │
│   │   ├── OrderPanel/
│   │   │   ├── OrderPanel.tsx       # Full order entry form
│   │   │   ├── OrderTypeSelect.tsx  # Market/Limit/Stop/StopLimit dropdown
│   │   │   ├── OrderPreviewModal.tsx# Confirmation modal
│   │   │   └── BidAskDisplay.tsx    # Live bid/ask spread strip
│   │   │
│   │   ├── RightPanel/
│   │   │   ├── RightPanel.tsx       # Tab container
│   │   │   ├── PortfolioTab.tsx     # Summary + positions table
│   │   │   ├── OrdersTab.tsx        # Pending orders + history
│   │   │   └── NewsTab.tsx          # News headlines feed
│   │   │
│   │   ├── MoodOverlay/
│   │   │   └── CircuitBreakerBanner.tsx  # Full-width halt banner
│   │   │
│   │   ├── Lobby/
│   │   │   ├── LobbyScreen.tsx      # Mode selection home screen
│   │   │   ├── ModeCard.tsx         # Individual mode card
│   │   │   └── Leaderboard.tsx      # Daily challenge + speed round boards
│   │   │
│   │   └── shared/
│   │       ├── PriceFlash.tsx       # Animated price tick flash component
│   │       ├── ChangeIndicator.tsx  # ▲/▼ with color
│   │       ├── Modal.tsx            # Generic modal wrapper
│   │       ├── Toast.tsx            # Order fill / error notifications
│   │       └── Spinner.tsx          # Loading state
│   │
│   ├── store/
│   │   ├── index.ts                 # Zustand store composition
│   │   ├── marketStore.ts           # Live price state, index, VIX, halt state
│   │   ├── portfolioStore.ts        # Cash, positions, order history
│   │   ├── uiStore.ts               # Selected stock, active tab, sidebar state
│   │   └── settingsStore.ts         # API key, chart settings, game mode
│   │
│   ├── services/
│   │   ├── polygonREST.ts           # Polygon.io REST API client (candles, snapshot, news)
│   │   ├── polygonWS.ts             # Polygon.io WebSocket client (real-time ticks)
│   │   ├── marketCalendar.ts        # NYSE holiday + half-day logic
│   │   ├── orderEngine.ts           # Order matching, fill logic, circuit breaker checks
│   │   └── speedRoundEngine.ts      # Speed round playback engine
│   │
│   ├── data/
│   │   ├── sp500Constituents.ts     # Static list of all S&P 500 tickers + metadata
│   │   ├── nyseHolidays.ts          # NYSE holidays 2024–2030 + computation function
│   │   └── sectorMap.ts             # Sector → ticker mappings
│   │
│   ├── hooks/
│   │   ├── useMarketOpen.ts         # Returns boolean + status string for current market state
│   │   ├── useTickPrice.ts          # Subscribe to price updates for a ticker from store
│   │   ├── usePortfolioValue.ts     # Computed total portfolio value from positions + cash
│   │   ├── useOrderFill.ts          # Watches pending orders against live prices
│   │   └── useSP500Benchmark.ts     # Computes portfolio return vs S&P 500 return
│   │
│   ├── types/
│   │   ├── market.types.ts          # Price ticks, candles, quotes, index data
│   │   ├── portfolio.types.ts       # Position, Order, OrderType, Fill
│   │   ├── stock.types.ts           # StockMeta, Sector, Constituent
│   │   └── game.types.ts            # GameMode, SessionResult, LeaderboardEntry
│   │
│   └── utils/
│       ├── formatters.ts            # Currency, percentage, large-number formatters
│       ├── colorHelpers.ts          # Green/red/grey logic for price changes
│       ├── etTime.ts                # ET timezone conversion utilities
│       └── circuitBreaker.ts        # MWCB threshold calculation helpers
```

---

### Data Models

#### StockMeta
```typescript
interface StockMeta {
  ticker: string;                    // e.g. "AAPL"
  name: string;                      // e.g. "Apple Inc."
  sector: GICSSector;                // one of 11 sector enum values
  marketCap: number;                 // in USD
  indexWeight: number;               // 0–1 (proportion of S&P 500)
  beta: number;                      // relative to S&P 500
  peRatio: number | null;
  eps: number | null;
  dividendYield: number | null;      // as decimal, e.g. 0.0044 = 0.44%
}

type GICSSector =
  | 'Information Technology'
  | 'Health Care'
  | 'Financials'
  | 'Consumer Discretionary'
  | 'Communication Services'
  | 'Industrials'
  | 'Consumer Staples'
  | 'Energy'
  | 'Real Estate'
  | 'Materials'
  | 'Utilities';
```

#### LiveQuote
```typescript
interface LiveQuote {
  ticker: string;
  price: number;                     // last trade price
  bid: number;
  ask: number;
  open: number;                      // session open
  high: number;                      // session high
  low: number;                       // session low
  prevClose: number;
  change: number;                    // price - prevClose
  changePct: number;                 // (price - prevClose) / prevClose * 100
  volume: number;                    // session volume
  avgVolume: number;                 // 30-day average daily volume
  relativeVolume: number;            // volume / avgVolume
  week52High: number;
  week52Low: number;
  afterHoursPrice: number | null;
  isHalted: boolean;                 // LULD halt status
  timestamp: number;                 // Unix ms
}
```

#### OHLCVCandle
```typescript
interface OHLCVCandle {
  time: number;                      // Unix timestamp (seconds, for Lightweight Charts)
  open: number;
  high: number;
  low: number;
  close: number;
  volume: number;
}
```

#### Position
```typescript
interface Position {
  ticker: string;
  shares: number;                    // integer; no fractional shares
  avgCostBasis: number;              // weighted average cost per share
  totalCost: number;                 // avgCostBasis × shares
  openedAt: number;                  // Unix ms of first purchase
  fills: Fill[];                     // individual purchase/sale records
}
```

#### Fill
```typescript
interface Fill {
  orderId: string;                   // UUID
  ticker: string;
  side: 'buy' | 'sell';
  shares: number;
  price: number;                     // execution price per share
  total: number;                     // shares × price
  filledAt: number;                  // Unix ms
}
```

#### Order
```typescript
interface Order {
  id: string;                        // UUID (crypto.randomUUID())
  ticker: string;
  side: 'buy' | 'sell';
  type: 'market' | 'limit' | 'stop' | 'stop-limit';
  shares: number;
  limitPrice: number | null;         // for limit and stop-limit
  stopPrice: number | null;          // for stop and stop-limit
  duration: 'day' | 'gtc';
  status: 'pending' | 'filled' | 'cancelled' | 'expired';
  submittedAt: number;               // Unix ms
  expiresAt: number | null;          // Unix ms (null for GTC)
  fill: Fill | null;                 // populated when filled
}
```

#### PortfolioState
```typescript
interface PortfolioState {
  mode: GameMode;
  cash: number;
  startingCash: number;
  positions: Record<string, Position>;   // keyed by ticker
  pendingOrders: Order[];
  orderHistory: Order[];                  // max 100 entries
  sessionStartedAt: number;              // Unix ms
  sessionStartSP500: number;             // S&P 500 index value at session start
}

type GameMode = 'free-play' | 'daily-challenge' | 'speed-round';
```

#### MarketState
```typescript
interface MarketState {
  sp500Value: number;
  sp500PrevClose: number;
  sp500ChangePct: number;
  vix: number;
  marketStatus: 'open' | 'closed' | 'halted' | 'half-day';
  haltLevel: 1 | 2 | 3 | null;
  haltResumesAt: number | null;          // Unix ms
  haltTriggered: { level1: boolean; level2: boolean; level3: boolean };
  quotes: Record<string, LiveQuote>;     // keyed by ticker
  lastUpdated: number;                   // Unix ms
}
```

#### LeaderboardEntry
```typescript
interface LeaderboardEntry {
  date: string;                          // ISO date string YYYY-MM-DD
  mode: 'daily-challenge' | 'speed-round';
  startingBalance: number;
  endingBalance: number;
  returnPct: number;
  sp500ReturnPct: number;                // S&P 500 return for same period
  beatenMarket: boolean;
}
```

---

### Key Algorithms

#### Order Fill Engine (`services/orderEngine.ts`)

Called every time a new price tick arrives for a ticker. Checks all pending orders for that ticker.

```typescript
function checkOrderFills(
  ticker: string,
  quote: LiveQuote,
  pendingOrders: Order[],
  marketState: MarketState
): Fill[] {
  const fills: Fill[] = [];

  if (marketState.marketStatus === 'halted') return fills; // no fills during MWCB halt
  if (quote.isHalted) return fills; // no fills during LULD halt for this stock

  for (const order of pendingOrders.filter(o => o.ticker === ticker)) {

    if (order.type === 'market') {
      const execPrice = order.side === 'buy' ? quote.ask : quote.bid;
      fills.push(createFill(order, execPrice));

    } else if (order.type === 'limit') {
      if (order.side === 'buy' && quote.ask <= order.limitPrice!) {
        fills.push(createFill(order, order.limitPrice!));
      } else if (order.side === 'sell' && quote.bid >= order.limitPrice!) {
        fills.push(createFill(order, order.limitPrice!));
      }

    } else if (order.type === 'stop') {
      if (order.side === 'buy' && quote.ask >= order.stopPrice!) {
        const execPrice = quote.ask; // market execution at current ask
        fills.push(createFill(order, execPrice));
      } else if (order.side === 'sell' && quote.bid <= order.stopPrice!) {
        const execPrice = quote.bid;
        fills.push(createFill(order, execPrice));
      }

    } else if (order.type === 'stop-limit') {
      // stop-limit: first check if stop is triggered, then treat as limit
      if (order.side === 'sell' && quote.bid <= order.stopPrice! && quote.bid >= order.limitPrice!) {
        fills.push(createFill(order, order.limitPrice!));
      } else if (order.side === 'buy' && quote.ask >= order.stopPrice! && quote.ask <= order.limitPrice!) {
        fills.push(createFill(order, order.limitPrice!));
      }
      // If price gaps through limit: no fill (order stays pending or expires)
    }
  }

  return fills;
}
```

#### Day Order Expiry

Run once at market close (4:00 PM ET):
```typescript
function expireDayOrders(pendingOrders: Order[]): Order[] {
  const now = Date.now();
  return pendingOrders.map(order => {
    if (order.duration === 'day' && order.status === 'pending') {
      return { ...order, status: 'expired' };
    }
    return order;
  });
}
```

#### Position Cost Basis Update (after a buy fill)
```typescript
function updatePosition(existing: Position | undefined, fill: Fill): Position {
  if (!existing) {
    return {
      ticker: fill.ticker,
      shares: fill.shares,
      avgCostBasis: fill.price,
      totalCost: fill.total,
      openedAt: fill.filledAt,
      fills: [fill],
    };
  }
  const newShares = existing.shares + fill.shares;
  const newTotalCost = existing.totalCost + fill.total;
  return {
    ...existing,
    shares: newShares,
    avgCostBasis: newTotalCost / newShares,
    totalCost: newTotalCost,
    fills: [...existing.fills, fill],
  };
}
```

#### Portfolio Value Computation
```typescript
function computePortfolioValue(
  cash: number,
  positions: Record<string, Position>,
  quotes: Record<string, LiveQuote>
): {
  totalValue: number;
  investedValue: number;
  unrealizedPnL: number;
  unrealizedPnLPct: number;
} {
  let investedValue = 0;
  let costBasis = 0;

  for (const [ticker, position] of Object.entries(positions)) {
    const quote = quotes[ticker];
    if (quote) {
      investedValue += position.shares * quote.price;
      costBasis += position.totalCost;
    }
  }

  const totalValue = cash + investedValue;
  const unrealizedPnL = investedValue - costBasis;
  const unrealizedPnLPct = costBasis > 0 ? (unrealizedPnL / costBasis) * 100 : 0;

  return { totalValue, investedValue, unrealizedPnL, unrealizedPnLPct };
}
```

#### Market Calendar (`services/marketCalendar.ts`)

```typescript
interface MarketDay {
  status: 'open' | 'closed' | 'half-day';
  closeTime: string; // "16:00" or "13:00" for half-days
}

function getMarketDayStatus(date: Date): MarketDay {
  const dayOfWeek = date.getDay(); // 0 = Sun, 6 = Sat
  if (dayOfWeek === 0 || dayOfWeek === 6) {
    return { status: 'closed', closeTime: '16:00' };
  }

  const isoDate = formatISO(date, { representation: 'date' }); // YYYY-MM-DD

  if (NYSE_HOLIDAYS.includes(isoDate)) {
    return { status: 'closed', closeTime: '16:00' };
  }

  if (NYSE_HALF_DAYS.includes(isoDate)) {
    return { status: 'half-day', closeTime: '13:00' };
  }

  return { status: 'open', closeTime: '16:00' };
}

function isMarketCurrentlyOpen(): boolean {
  const nowET = getCurrentETTime(); // returns Date in ET
  const dayStatus = getMarketDayStatus(nowET);
  if (dayStatus.status === 'closed') return false;

  const hours = nowET.getHours();
  const minutes = nowET.getMinutes();
  const timeInMinutes = hours * 60 + minutes;

  const openTime = 9 * 60 + 30;   // 570 minutes
  const closeTime = dayStatus.status === 'half-day'
    ? 13 * 60               // 780 minutes
    : 16 * 60;              // 960 minutes

  return timeInMinutes >= openTime && timeInMinutes < closeTime;
}
```

#### Circuit Breaker Monitor (`utils/circuitBreaker.ts`)

```typescript
function evaluateCircuitBreaker(
  currentSP500: number,
  prevCloseSP500: number,
  haltTriggered: { level1: boolean; level2: boolean; level3: boolean },
  currentETTime: Date
): { shouldHalt: boolean; level: 1 | 2 | 3 | null; remainingMinutes: number } {

  const pctDrop = ((currentSP500 - prevCloseSP500) / prevCloseSP500) * 100;
  const etHours = currentETTime.getHours();
  const etMinutes = currentETTime.getMinutes();
  const minutesSinceMidnight = etHours * 60 + etMinutes;
  const cutoffTime = 15 * 60 + 25; // 3:25 PM = 925 minutes

  if (!haltTriggered.level3 && pctDrop <= -20) {
    return { shouldHalt: true, level: 3, remainingMinutes: Infinity };
  }
  if (!haltTriggered.level2 && pctDrop <= -13 && minutesSinceMidnight < cutoffTime) {
    return { shouldHalt: true, level: 2, remainingMinutes: 15 };
  }
  if (!haltTriggered.level1 && pctDrop <= -7 && minutesSinceMidnight < cutoffTime) {
    return { shouldHalt: true, level: 1, remainingMinutes: 15 };
  }

  return { shouldHalt: false, level: null, remainingMinutes: 0 };
}
```

#### Speed Round Engine (`services/speedRoundEngine.ts`)

```typescript
class SpeedRoundEngine {
  private candles: OHLCVCandle[];        // prior session 1-minute candles (390 candles for full day)
  private currentIndex: number = 0;
  private playbackMultiplier: number = 10; // 10× speed
  private intervalId: ReturnType<typeof setInterval> | null = null;
  private sessionDurationMs: number = 5 * 60 * 1000; // 5 minutes real time

  // Candle interval in real time at 10× speed:
  // 1 minute of market time = 6 seconds of real time
  private readonly TICK_INTERVAL_MS = (60 / this.playbackMultiplier) * 1000; // 6000ms

  start(candles: OHLCVCandle[], onTick: (candle: OHLCVCandle) => void, onEnd: () => void) {
    this.candles = candles;
    this.currentIndex = 0;
    const sessionEnd = Date.now() + this.sessionDurationMs;

    this.intervalId = setInterval(() => {
      if (Date.now() >= sessionEnd || this.currentIndex >= this.candles.length) {
        this.stop();
        onEnd();
        return;
      }
      onTick(this.candles[this.currentIndex]);
      this.currentIndex++;
    }, this.TICK_INTERVAL_MS);
  }

  stop() {
    if (this.intervalId !== null) {
      clearInterval(this.intervalId);
      this.intervalId = null;
    }
  }
}
```

---

### WebSocket Integration (Polygon.io)

```typescript
// services/polygonWS.ts

const WS_URL = 'wss://socket.polygon.io/stocks';

class PolygonWebSocket {
  private ws: WebSocket | null = null;
  private apiKey: string;
  private subscribedTickers: Set<string> = new Set();
  private onTick: (ticker: string, price: number, bid: number, ask: number) => void;

  constructor(apiKey: string, onTick: typeof this.onTick) {
    this.apiKey = apiKey;
    this.onTick = onTick;
  }

  connect() {
    this.ws = new WebSocket(WS_URL);

    this.ws.onopen = () => {
      this.send({ action: 'auth', params: this.apiKey });
    };

    this.ws.onmessage = (event) => {
      const messages: PolygonMessage[] = JSON.parse(event.data);
      for (const msg of messages) {
        if (msg.ev === 'authenticated') {
          this.resubscribeAll();
        }
        // Trade tick (T.*)
        if (msg.ev === 'T') {
          this.onTick(msg.sym, msg.p, msg.bx ?? msg.p, msg.ax ?? msg.p);
        }
        // Quote tick (Q.*) — bid/ask
        if (msg.ev === 'Q') {
          this.onTick(msg.sym, msg.bp, msg.bp, msg.ap);
        }
      }
    };

    this.ws.onclose = () => {
      // Reconnect after 3 seconds
      setTimeout(() => this.connect(), 3000);
    };
  }

  subscribe(tickers: string[]) {
    const channels = tickers.flatMap(t => [`T.${t}`, `Q.${t}`]);
    this.send({ action: 'subscribe', params: channels.join(',') });
    tickers.forEach(t => this.subscribedTickers.add(t));
  }

  private resubscribeAll() {
    if (this.subscribedTickers.size > 0) {
      this.subscribe([...this.subscribedTickers]);
    }
  }

  private send(payload: object) {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(payload));
    }
  }

  disconnect() {
    this.ws?.close();
  }
}
```

---

### REST API Integration (Polygon.io)

```typescript
// services/polygonREST.ts

const BASE_URL = 'https://api.polygon.io';

async function fetchCandles(
  ticker: string,
  multiplier: number,        // e.g. 1
  timespan: 'minute' | 'hour' | 'day' | 'week' | 'month',
  from: string,              // YYYY-MM-DD
  to: string,                // YYYY-MM-DD
  apiKey: string
): Promise<OHLCVCandle[]> {
  const url = `${BASE_URL}/v2/aggs/ticker/${ticker}/range/${multiplier}/${timespan}/${from}/${to}?adjusted=true&sort=asc&limit=50000&apiKey=${apiKey}`;
  const response = await axios.get(url);
  return response.data.results.map((r: any) => ({
    time: Math.floor(r.t / 1000), // ms → seconds for Lightweight Charts
    open: r.o,
    high: r.h,
    low: r.l,
    close: r.c,
    volume: r.v,
  }));
}

async function fetchSnapshot(
  tickers: string[],
  apiKey: string
): Promise<Record<string, LiveQuote>> {
  const tickerList = tickers.join(',');
  const url = `${BASE_URL}/v2/snapshot/locale/us/markets/stocks/tickers?tickers=${tickerList}&apiKey=${apiKey}`;
  const response = await axios.get(url);
  const quotes: Record<string, LiveQuote> = {};

  for (const item of response.data.tickers) {
    quotes[item.ticker] = {
      ticker: item.ticker,
      price: item.day.c,
      bid: item.lastQuote.P,
      ask: item.lastQuote.S,
      open: item.day.o,
      high: item.day.h,
      low: item.day.l,
      prevClose: item.prevDay.c,
      change: item.day.c - item.prevDay.c,
      changePct: ((item.day.c - item.prevDay.c) / item.prevDay.c) * 100,
      volume: item.day.v,
      avgVolume: item.day.av ?? 0,
      relativeVolume: item.day.av ? item.day.v / item.day.av : 1,
      week52High: 0, // fetched separately from /v3/reference/tickers/{ticker}
      week52Low: 0,
      afterHoursPrice: item.lastTrade?.p ?? null,
      isHalted: false,
      timestamp: Date.now(),
    };
  }

  return quotes;
}

async function fetchNews(ticker: string, apiKey: string): Promise<NewsItem[]> {
  const url = `${BASE_URL}/v2/reference/news?ticker=${ticker}&limit=20&apiKey=${apiKey}`;
  const response = await axios.get(url);
  return response.data.results.map((n: any) => ({
    id: n.id,
    title: n.title,
    source: n.publisher.name,
    url: n.article_url,
    publishedAt: new Date(n.published_utc).getTime(),
  }));
}
```

---

### Zustand Store (Portfolio)

```typescript
// store/portfolioStore.ts

import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface PortfolioStore extends PortfolioState {
  setMode: (mode: GameMode) => void;
  resetPortfolio: (startingCash: number) => void;
  submitOrder: (order: Order) => void;
  fillOrder: (orderId: string, fill: Fill) => void;
  cancelOrder: (orderId: string) => void;
  expireDayOrders: () => void;
}

export const usePortfolioStore = create<PortfolioStore>()(
  persist(
    (set, get) => ({
      mode: 'free-play',
      cash: 100000,
      startingCash: 100000,
      positions: {},
      pendingOrders: [],
      orderHistory: [],
      sessionStartedAt: Date.now(),
      sessionStartSP500: 0,

      setMode: (mode) => set({ mode }),

      resetPortfolio: (startingCash) => set({
        cash: startingCash,
        startingCash,
        positions: {},
        pendingOrders: [],
        orderHistory: [],
        sessionStartedAt: Date.now(),
      }),

      submitOrder: (order) => set(state => ({
        pendingOrders: [...state.pendingOrders, order],
      })),

      fillOrder: (orderId, fill) => set(state => {
        const order = state.pendingOrders.find(o => o.id === orderId);
        if (!order) return state;

        const filledOrder = { ...order, status: 'filled' as const, fill };

        // Update cash
        const cashDelta = fill.side === 'buy'
          ? -(fill.shares * fill.price)
          : (fill.shares * fill.price);

        // Update position
        const existingPosition = state.positions[fill.ticker];
        let newPositions = { ...state.positions };

        if (fill.side === 'buy') {
          newPositions[fill.ticker] = updatePosition(existingPosition, fill);
        } else {
          // Sell: reduce shares
          const pos = existingPosition;
          if (!pos) return state;
          const newShares = pos.shares - fill.shares;
          if (newShares <= 0) {
            delete newPositions[fill.ticker];
          } else {
            newPositions[fill.ticker] = {
              ...pos,
              shares: newShares,
              totalCost: pos.avgCostBasis * newShares,
              fills: [...pos.fills, fill],
            };
          }
        }

        return {
          cash: state.cash + cashDelta,
          positions: newPositions,
          pendingOrders: state.pendingOrders.filter(o => o.id !== orderId),
          orderHistory: [filledOrder, ...state.orderHistory].slice(0, 100),
        };
      }),

      cancelOrder: (orderId) => set(state => {
        const order = state.pendingOrders.find(o => o.id === orderId);
        if (!order) return state;
        const cancelled = { ...order, status: 'cancelled' as const };
        return {
          pendingOrders: state.pendingOrders.filter(o => o.id !== orderId),
          orderHistory: [cancelled, ...state.orderHistory].slice(0, 100),
        };
      }),

      expireDayOrders: () => set(state => {
        const expired = state.pendingOrders
          .filter(o => o.duration === 'day')
          .map(o => ({ ...o, status: 'expired' as const }));
        const surviving = state.pendingOrders.filter(o => o.duration === 'gtc');
        return {
          pendingOrders: surviving,
          orderHistory: [...expired, ...state.orderHistory].slice(0, 100),
        };
      }),
    }),
    {
      name: 'sim-broker-portfolio',
      partialize: (state) => ({
        mode: state.mode,
        cash: state.cash,
        startingCash: state.startingCash,
        positions: state.positions,
        pendingOrders: state.pendingOrders,
        orderHistory: state.orderHistory,
        sessionStartedAt: state.sessionStartedAt,
        sessionStartSP500: state.sessionStartSP500,
      }),
    }
  )
);
```

---

### CandlestickChart Component

```typescript
// components/Chart/CandlestickChart.tsx

import { useEffect, useRef } from 'react';
import { createChart, IChartApi, ISeriesApi, CandlestickData } from 'lightweight-charts';

interface Props {
  candles: OHLCVCandle[];
  newTick?: OHLCVCandle;        // real-time update to last candle
  indicators: IndicatorSettings;
}

export function CandlestickChart({ candles, newTick, indicators }: Props) {
  const containerRef = useRef<HTMLDivElement>(null);
  const chartRef = useRef<IChartApi | null>(null);
  const candleSeriesRef = useRef<ISeriesApi<'Candlestick'> | null>(null);

  // Initialize chart on mount
  useEffect(() => {
    if (!containerRef.current) return;

    const chart = createChart(containerRef.current, {
      width: containerRef.current.clientWidth,
      height: containerRef.current.clientHeight,
      layout: {
        background: { color: '#0d1117' },
        textColor: '#c9d1d9',
      },
      grid: {
        vertLines: { color: '#21262d' },
        horzLines: { color: '#21262d' },
      },
      crosshair: { mode: 1 },
      rightPriceScale: { borderColor: '#21262d' },
      timeScale: { borderColor: '#21262d', timeVisible: true },
    });

    const candleSeries = chart.addCandlestickSeries({
      upColor: '#3fb950',
      downColor: '#f85149',
      borderUpColor: '#3fb950',
      borderDownColor: '#f85149',
      wickUpColor: '#3fb950',
      wickDownColor: '#f85149',
    });

    candleSeries.setData(candles as CandlestickData[]);
    chart.timeScale().fitContent();

    chartRef.current = chart;
    candleSeriesRef.current = candleSeries;

    // Resize observer
    const observer = new ResizeObserver(() => {
      chart.applyOptions({ width: containerRef.current!.clientWidth });
    });
    observer.observe(containerRef.current);

    return () => {
      observer.disconnect();
      chart.remove();
    };
  }, []);

  // Update candle data when timeframe changes
  useEffect(() => {
    candleSeriesRef.current?.setData(candles as CandlestickData[]);
    chartRef.current?.timeScale().fitContent();
  }, [candles]);

  // Real-time tick update (update last candle only)
  useEffect(() => {
    if (newTick) {
      candleSeriesRef.current?.update(newTick as CandlestickData);
    }
  }, [newTick]);

  return <div ref={containerRef} className="w-full h-full" />;
}
```

---

### Visual Design System

#### Color Palette (CSS custom properties)
```css
:root {
  --bg-primary:     #0d1117;   /* Deep navy-black — main background */
  --bg-secondary:   #161b22;   /* Slightly lighter — panels, sidebar */
  --bg-tertiary:    #21262d;   /* Cards, inputs, table rows */
  --bg-hover:       #30363d;   /* Hover states */

  --text-primary:   #e6edf3;   /* Main text */
  --text-secondary: #8b949e;   /* Labels, secondary info */
  --text-muted:     #484f58;   /* Disabled, placeholder */

  --green:          #3fb950;   /* Positive / bullish */
  --green-dim:      #1a3a1e;   /* Green tint background */
  --red:            #f85149;   /* Negative / bearish */
  --red-dim:        #3d1a1a;   /* Red tint background */
  --amber:          #d29922;   /* Warning / volatile */
  --amber-dim:      #3d2e00;

  --accent:         #58a6ff;   /* Blue — interactive elements, links */
  --accent-dim:     #1a2a3d;

  --border:         #30363d;   /* Dividers and panel borders */
  --shadow:         rgba(0,0,0,0.5);

  /* Market Mood dynamic overrides */
  --mood-accent:    var(--accent);  /* Changes based on market mood */
}

/* Bull day mood */
[data-mood="bull"] { --mood-accent: var(--green); }
/* Bear day mood */
[data-mood="bear"] { --mood-accent: var(--red); }
/* Volatile mood */
[data-mood="volatile"] { --mood-accent: var(--amber); }
```

#### Typography
- **Display / Logo:** `'JetBrains Mono'` (monospaced — reinforces terminal/trading aesthetic)
- **Price numbers:** `'JetBrains Mono'` or `'Roboto Mono'` — monospaced for stable digit layout
- **Body / Labels:** `'Inter'` — clean, readable at small sizes
- All prices and numbers: `tabular-nums` CSS property to prevent layout shift on tick updates

#### Price Flash Animation
```css
@keyframes priceFlash {
  0%   { background-color: transparent; }
  15%  { background-color: rgba(255, 255, 255, 0.25); }
  100% { background-color: transparent; }
}

.price-flash {
  animation: priceFlash 300ms ease-out;
}
```

Triggered by adding and immediately removing the `price-flash` class from the price element using a `setTimeout`. The class is re-added on each new tick.

#### Ticker Tape Animation
```css
.ticker-tape-track {
  display: flex;
  width: max-content;
  animation: tickerScroll 120s linear infinite;
}

@keyframes tickerScroll {
  0%   { transform: translateX(0); }
  100% { transform: translateX(-50%); }
}

/* Track is duplicated in DOM to create seamless loop */
/* Pause on circuit breaker: */
[data-market-status="halted"] .ticker-tape-track {
  animation-play-state: paused;
}
```

---

### Accessibility Requirements

- All interactive elements are keyboard-navigable (Tab order follows visual layout)
- Buttons and inputs have `aria-label` attributes where icon-only
- Price change colors are never the only indicator — `▲` / `▼` arrow characters accompany green/red
- Chart panel has `role="img"` with `aria-label="Candlestick chart for [TICKER]"`
- Modal overlays trap focus (focus-lock); Escape key closes all modals
- HALTED status is announced via `aria-live="assertive"` region
- Minimum touch target size: 44×44px on all interactive elements

---

### Performance Goals

- Initial page load (cold start, no cache): < 3 seconds on a typical broadband connection
- Chart render on timeframe switch: < 200ms (Lightweight Charts is highly optimized)
- Price tick → UI update latency: < 50ms (WebSocket message to DOM update)
- Portfolio value recomputation on tick: < 5ms (computed from in-memory Zustand store)
- Ticker tape: CSS-only animation, no JS timers (zero JS execution cost)
- Snapshot API poll (REST fallback when WS disconnected): every 5 seconds for focused stock, every 60 seconds for watchlist
- Chart historical data fetch: cached in memory per ticker per timeframe for session duration; re-fetched on timeframe change only

---

### Edge Cases & Error States

| Scenario | Behavior |
|----------|----------|
| API key not configured | App shows a "Configure API Key" onboarding modal on first load |
| API connection fails | Toast: "Unable to connect to market data. Retrying…"; chart shows last known data with "DATA DELAYED" badge |
| WebSocket disconnects | Automatic reconnect every 3 seconds; header shows amber "● RECONNECTING" status |
| Market closed on load | "Markets Closed" banner shown; all chart/portfolio features work with delayed data |
| Speed Round data unavailable (API failure) | Speed Round falls back to static sample dataset (30 representative candles per stock) embedded in app |
| Buying more than available cash | "Insufficient funds" inline error; Submit button disabled |
| Selling more shares than held | "Insufficient shares" inline error |
| Placing an order on a LULD-halted stock | Order panel shows halt warning; order submission blocked with message |
| GTC order >30 days old | System checks expiry date on each session start; expired GTC orders moved to history with status `expired` |
| Daily Challenge mode — session already played today | Shows today's result and leaderboard; "Come back tomorrow" message; no new orders accepted |
| localStorage quota exceeded | Trim order history to 50 entries (from 100) and retry; if still failing, show warning toast |

---

### Testing Scenarios

**Unit Tests (Vitest)**

1. `orderEngine.checkOrderFills` — test all order types with mock quotes covering: fill, no-fill, halt blocking, gap-through stop-limit
2. `marketCalendar.isMarketCurrentlyOpen` — test all time boundary conditions (9:29 ET, 9:30 ET, 3:59 ET, 4:00 ET, Saturday, NYS holiday)
3. `circuitBreaker.evaluateCircuitBreaker` — test all three levels, before/after 3:25 PM cutoff, re-trigger prevention
4. `portfolioStore.fillOrder` — buy fill updates cash correctly; sell fill reduces shares; sell entire position removes ticker from positions
5. `updatePosition` — weighted average cost basis is computed correctly across multiple buy fills at different prices

**Integration Tests (React Testing Library)**

1. Full order submission flow: select stock → enter quantity → preview → confirm → order appears in Orders tab as pending → simulated tick triggers fill → position appears in Portfolio tab
2. Market closed state: mock time to 5:00 PM ET → order panel shows closed banner → submit button disabled in Daily Challenge mode
3. Circuit breaker flow: drive S&P 500 mock value to −7% of prevClose → banner appears → order panel disabled → 15-minute timer shown → timer expires → trading resumes

---

*This document serves as the complete implementation specification for SIM-BROKER. Any capable AI model should be able to generate a fully working React/Vite/TypeScript implementation from this document alone, without requiring additional context.*

*Built on research from: Sim-Day-Trader-grounding.md*
*Game Modes included: Free Play, Daily Challenge, Speed Round*
*Game Modes excluded: Historical Replay*
