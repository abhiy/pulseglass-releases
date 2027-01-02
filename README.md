# Abhi Bitcoin — Android APK Downloads

## Abhi Bitcoin v8.2.0 (Latest) — Ultimate 19-Panel Institutional Suite (Helix Gauge, Live Deribit GEX, DOM Surface, TPO, Correlation)

- **ARM64 (Modern Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v8.2.0-arm64.apk
  - Size: `18253967` bytes (18.3 MB)
  - SHA-256: `659e16c654cb026c2378148e218b6050c2311beca88c9f2bb0687eb430c7a618`
- **ARMv7 (32-bit / Older Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v8.2.0-armv7.apk
  - Size: `16038035` bytes (16.0 MB)
  - SHA-256: `fa085d84e2734ebe22f4b14fb5264aa0cf2e764579ff9adb299fa3f042b4a895`

### What's New in v8.2.0 (All 19 User Reference Screenshots Integrated)
- **New `Helix/GEX` Workspace** (1-tap from **`Charts → HELIX`** and **`INTEL → Helix/GEX`**), accelerated with `RepaintBoundary` on every custom chart:
  - **Master Conviction Radial Gauge (0.0–10.0 arc needle)** + 5-bar Component Breakdown + AMD Phase + Thesis *(Helix style)*.
  - **Live Deribit BTC Options GEX & OPEX Terminal** (`990` real live contracts via Deribit public API): live **OPEX Countdown**, **Call Wall**, **Put Wall**, **Max Pain**, **Put/Call Ratio**, **ATM IV%**, and Call/Put OI Strike Bar Chart *(BackQuant / Kiyotaka style)*.
  - **MMT Footprint Total Vol & Delta Vol Strip** beneath recent bars.
  - **DOM Surface Session Heatmap + Executed Trade Bubbles** (recorded from live order-book snapshots, capped at 24 rows for smooth low-RAM Android performance).
  - **TPO Market Profile** (`VAL / POC / VAH` + 70% Value Area block histogram) *(Quantower style)*.
  - **RFQ Aggregated Multi-Tier Spread Ladder** (`BTC / ETH / SOL` tiered bps spread cards).
  - **Real Pearson Correlation Matrix** (`BTC / ETH / SOL / BNB / XRP` — computed from real cached candle returns; never fabricated).
  - **Pulsar Risk Controls** (`Daily Loss` meter + `Drawdown %` + **`Close Wins` / `Close Loss` / `Close All`** quick paper controls).
  - **Compact Market Movers Heatmap Grid** (12 top movers, tap to open Chart).
- Preserves 100% of v8.1.0 (`Pro Term`), v8.0.0 (`AI v8.0`, `Paper Autopilot`, `Risk Guard`, locked Real Adapter, `Monte Carlo`), v7.3.0 (`ForexFactory + Investing.com`), v7.2.0 (`Regime Filter`, `Data Quality Monitor`), and v7.1.0 (`Sweep+BOS`).

---

## Abhi Bitcoin v8.1.0 (Latest) — Pro Terminal UI Edition (MMT Pro / Aggr / Kraken / Exocharts Inspired)

- **ARM64 (Modern Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v8.1.0-arm64.apk
  - Size: `18188431` bytes (18.2 MB)
  - SHA-256: `c6ca969b65e5f06178b17785caed2a97306b3e98164e0b2e67047761e626c734`
- **ARMv7 (32-bit / Older Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v8.1.0-armv7.apk
  - Size: `15956115` bytes (16.0 MB)
  - SHA-256: `75d162459f1b3dd215efa395b65cd45a500115f5cdff1caace2394e25ed65ee9`

### What's New in v8.1.0
- **New `PRO TERM` Workspace** (1-tap from **`Charts → PRO TERM`** and **`INTEL → Pro Term`**):
  - **BTC / ETH / SOL Live Ticker Cards** with real cached-close mini sparklines (zero synthetic randomness).
  - **Multi-Exchange Quotes Strip** across all 9 live Spot+Futures feeds with `$ diff` vs median & latency (`ms`).
  - **CVD Suite (`Spot Agg` vs `Perp Agg`)** with centered zero-axis horizontal delta bars per exchange (MMT Pro / Aggr style).
  - **Cumulative Order Book Depth Curve** (Kraken Pro mountain chart) + **DOM Liquidity Ladder** with shaded `WALL` highlights.
  - **Split Bid/Ask Volume Profile** with `POC` highlight and compact delta labels (Exocharts style).
  - **Whale-Highlighted Live Trade Tape** (full-row neon green/red highlight for `$100K+` executed prints, `$5K+ / $25K+` & `WHALES` filters).
  - **Responsive 2-Column Layout** on wide/landscape screens + **Live Dual `IST` / `UTC` Clock & Latency Footer**.
- Preserves 100% of v8.0.0 (`AI v8.0`, `Paper Autopilot`, `Risk Guard`, locked Real Adapter, `Monte Carlo`, `ForexFactory + Investing.com`, `Sweep+BOS`, `Regime Filter`, `Data Quality Monitor`, SQLite Recorder).

---

## Abhi Bitcoin v8.0.0 (Latest) — Institutional Terminal & Autonomous AI Sweep Trading System

- **ARM64 (Modern Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v8.0.0-arm64.apk
  - Size: `18188431` bytes (18.2 MB)
  - SHA-256: `5e709140d394ba4225b5955a894ba7b2bab7e5262752acabcd9b95f1c39b084d`
- **ARMv7 (32-bit / Older Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v8.0.0-armv7.apk
  - Size: `15890579` bytes (15.9 MB)
  - SHA-256: `ed2aaa8c7375ce4e529c519a5d8994448036a2f5c4800ecbabbc3e9293458978`

### What's New in v8.0.0
- **9 Independent Live Public Feeds** (added **Bybit Spot**, **OKX Spot**, and **Gate.io Spot** alongside Binance Spot/Futures, Bybit Linear, OKX Swap, Gate.io USDT Perp, and Hyperliquid).
- **Full 7-Timeframe Support (`1m · 5m · 15m · 30m · 1h · 4h · 1D`)** across Charts, Data Quality Monitor, and v8.0 Multi-TF Alignment Matrix.
- **Autonomous AI Sweep Agent (`INTEL → AI v8.0`)**:
  - **10-Check High Sweep SELL** & **10-Check Low Sweep BUY** deterministic engines.
  - **Closed-candle anti-repainting:** confirmed signals use bar `n - 2`; live forming-bar sweeps are tagged `PROVISIONAL`.
  - **Paper Trading Autopilot** on real market prices: partial profits (`40%` TP1 → SL to breakeven, `30%` TP2 → trailing stop, `30%` TP3), **never widens SL**, realistic fees & slippage, daily/monthly P&L, CSV Trade Journal export.
  - **Advanced Risk Guard:** default `0.5%` risk/trade (max `1.0%`), `-2.0%` daily loss stop, `3` max consecutive losses, max `1` simultaneous position, min `1:2` R:R, duplicate-setup guard, and red **Emergency Kill Switch**.
  - **Real Exchange Execution Adapter (Safety Locked):** Keystore AES-256-GCM credentials (Binance Futures & Bybit Linear, NO withdrawal permission), dual-gate unlock (`>= 5` paper trades + creds + user authorization + kill switch OFF), idempotent `clientOrderId` dedup — live POST remains hard-locked until separate security testing.
- **Monte Carlo Backtesting (200 seeded runs):** P5 / Median / P95 / Risk of Ruin + complete trade-by-trade report preview.
- **Upgraded Hindi & English AI Bitcoin Assistant:** grounded in live CVD, OI, Funding, Whales, Liquidations, Sweep Agent, Market Regime, Risk Guard, and Backtest data.
- Preserves ALL v7.3.0, v7.2.0, v7.1.0, and v7.0.0 modules (`ForexFactory + Investing.com`, `Sweep+BOS`, `Regime Filter`, `Data Quality Monitor`, `Spot/Fut`, `Footprint`, SQLite Recorder).

---

## Abhi Bitcoin v7.3.0 (Latest) — ForexFactory + Investing.com Live News & Hindi Big News Alerts

- **ARM64 (Modern Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v7.3.0-arm64.apk
  - Size: `18057359` bytes (18.1 MB)
  - SHA-256: `bc5a2d11e7975d840c86a63eb920f0a85c26ec1828c3ff146d3db929e5bd1a59`
- **ARMv7 (32-bit / Older Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v7.3.0-armv7.apk
  - Size: `15743123` bytes (15.7 MB)
  - SHA-256: `04a54e7ce9606c40cbcba1f45820105f14d362b881e0e86dfc0792a00424779e`

### What's New in v7.3.0
- **Live ForexFactory Economic Calendar** (`nfs.faireconomy.media/ff_calendar_thisweek.json`) with **IST conversion**, live **countdown (`LIVE NOW`, `in 24m`, `PASSED`)**, Forecast vs Previous, High/Medium/Low impact badges, and Hindi caution advice.
- **Live Investing.com Official RSS Feeds** + CoinTelegraph backup:
  - Investing.com Crypto/BTC (`news_301.rss`)
  - Investing.com Stock/Macro News (`news_25.rss`)
  - Investing.com Economy (`news_14.rss`)
  - Investing.com Forex (`news_1.rss`)
  - Investing.com Economic Indicators (`news_95.rss`)
  - CoinTelegraph (`cointelegraph.com/rss`)
- **Fixed Background Kotlin Service (`PulseAiVoiceService.kt`)**: replaced dead CryptoCompare (`401`) API with live Investing.com RSS + ForexFactory High-Impact JSON (alerts in Hindi within 30 minutes of High-impact events & on breaking 8+/10 news).
- **Macro Risk Window Banner** on Chart & Signals whenever a ForexFactory High-impact event is within `[-15m, +45m]` or a `9/10+` breaking story just arrived.
- **Per-Source Feed Health Strip** (`LIVE` / `OFF`, latency `ms`, item count), filter chips (`All`, `Big 8+`, `Inv BTC`, `Macro`, `Forex`, `ForexFactory`), **`Hindi Brief Suno`**, per-card Hindi speaker, and **Copy Article Link**.
- Preserves all v7.2.0, v7.1.0, and v7.0.0 modules.

---

## Abhi Bitcoin v7.2.0 (Latest) — Market Regime Filter, Per-Exchange Data Quality Monitor & 100% Live Data Transparency

- **ARM64 (Modern Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v7.2.0-arm64.apk
  - Size: `17975439` bytes (18.0 MB)
  - SHA-256: `61b4a0ca3dbc69425fd7f6e4ad626b23bd54c83316744e285d6c602f1d3b538f`
- **ARMv7 (32-bit / Older Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v7.2.0-armv7.apk
  - Size: `15644819` bytes (15.6 MB)
  - SHA-256: `88356119437d4d495143028a3f4ebf68b87ba62dd7ad8fffde4759b89dbf543f`

### What's New in v7.2.0
- **Market Regime Detection + Setup Filter** (`TRENDING`, `RANGING`, `HIGH VOLATILITY`, `LOW VOLATILITY`) using ATR(14)%, volatility ratio vs baseline, Bollinger Band width, Choppiness Index (14), and Kaufman Efficiency Ratio.
- Auto-tags every `5m / 15m / 1h / 4h / 1D` Sweep+BOS setup as **`PASS` / `CAUTION` / `FILTERED`** with English + Hindi reasons and a persistent **`Auto-Filter Setups by Regime`** toggle (never silently hides setups).
- **Per-Exchange Data Quality Monitor (`INTEL → Data Quality`)** covering all 6 independent feeds (`Binance SPOT`, `Binance FUTURES`, `OKX FUTURES`, `Bybit FUTURES`, `Gate.io FUTURES`, `Hyperliquid FUTURES`): Feed Latency (ms), Missing Candles count, WebSocket Disconnect count (`WS+REST` vs `REST`), Stale Age (seconds), and Price Difference vs Median (`$ diff` & `bps`).
- **100% Live Data Transparency Banner** across Chart, Intel Hub, and Signals clearly showing `100% LIVE`, `LIVE + REST`, `STALE LIVE`, or `SNAPSHOT (NOT LIVE)` — replaced misleading `FEED` label with honest `REST LIVE` / `STALE` / `FALLBACK`.
- Preserves all v7.1.0 & v7.0.0 modules (`Sweep+BOS`, `BTC v7.0`, `Spot/Fut`, `Footprint`, `Order Flow`, `SMC 2.0`, `Liquidity`, `AI v6.0`, `Backtest`, SQLite Recorder).

---

## Abhi Bitcoin v7.1.0 (Latest) — SMC Liquidity Sweep + BOS (5m · 15m · 1h · 4h · 1D)

- **ARM64 (Modern Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v7.1.0-arm64.apk
  - Size: `17909903` bytes (17.9 MB)
  - SHA-256: `d4559c58763d471edb95562b0d006e5b00dbf5cd7efbe0a8db30a5903a43a0a9`
- **ARMv7 (32-bit / Older Phones):** https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v7.1.0-armv7.apk
  - Size: `15595667` bytes (15.6 MB)
  - SHA-256: `b884292353c26fbea24aab572cafadd01ea0b108fb8cc7a42a3b0923c71b6900`

### What's New in v7.1.0
- Dedicated **SMC Liquidity Sweep + BOS** engine across **5m, 15m, 1h, 4h, 1D** (`BUY` / `SELL` / `WAIT` with `CONFIRMED`, `SWEEP ONLY`, `WAITING` stages and `LIVE` / `CACHED` tags).
- Automatic **Sweep level, BOS level, Entry Zone, Stop Loss, TP1/TP2/TP3, R:R**, and **Strength** score.
- One-tap **Plot on Chart** draws `SWEEP`, `BOS`, `ENT`, `SL`, `TP1`, `TP2`, `TP3` directly on the candlestick chart while preserving manual drawings.
- Available in **INTEL → Sweep+BOS**, **Chart** (5-TF matrix strip), and **AI 8-Check Signals** (5-TF strip).
- **Hindi AI Voice** alerts for fresh live confirmed Sweep+BOS setups (deduplicated) + manual speaker button per timeframe.
- Analytical / paper-trading only; preserves all v7.0.0 modules (`BTC v7.0`, `Spot/Fut`, `Footprint`, `Order Flow`, `SMC 2.0`, `Liquidity`, `AI v6.0`, `Backtest`, `Health & DB`).

---

Direct Chrome download links for **Abhi Bitcoin v7.0.0 – BTC Institutional Smart Money Trading Terminal** — signed (`v2 + v3`), zipaligned, `minSdk 24` (Android 7.0+), `targetSdk 34` (Android 14).

## Latest Release: v7.0.0 – Institutional Trading Upgrade

| Build | Direct Chrome Download | Size | SHA-256 |
|---|---|---|---|
| **ARM64 (Recommended — modern phones)** | [AbhiBitcoin-v7.0.0-arm64.apk](https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v7.0.0-arm64.apk) | 17,909,903 bytes (17.9 MB) | `2bba91ddca1868b1a46e0d0b4001d61a8611da51349a1266630bcfb6c0b9fb2d` |
| **ARMv7 (Older 32-bit Android phones)** | [AbhiBitcoin-v7.0.0-armv7.apk](https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v7.0.0-armv7.apk) | 15,562,899 bytes (15.6 MB) | `c5cab9b342f6e95f3452890008ce1b65c2bad114037597cda4eacdf361e20473` |

### What's New in v7.0.0 (All v6.0.0 features preserved)
- **BTC v7.0 Terminal (`INTEL → BTC v7.0`)**: Strict 12-input AI Trade Decision Engine returning **`BUY` / `SELL` / `NO TRADE`** with hard **Data Quality Gate** (`VERIFIED / DEGRADED / STALE / UNVERIFIED`) — refuses to generate signals from missing, stale, or unverified data! Includes Entry Zone, SL, TP1/TP2/TP3, R:R, Setup Invalidation, 12-item Confirmation Breakdown, **SQLite v2 Audit Log**, and **Institutional Sessions (`Asia / London / New York`)**.
- **Spot vs Futures Multi-Exchange CVD (`INTEL → Spot/Fut`)**: Independent live public feeds from **Binance Spot, Binance Futures, OKX Swap, Bybit Linear, Gate.io USDT Perp & Hyperliquid** — contract-size normalized, deduplicated (`exchange:marketType:tradeId`), price-reconciled (median & spread bps), with per-exchange latency (`ms`) and honest `UNAVAILABLE` states.
- **Multi-Bar Footprint Chart & Advanced Volume Profile (`INTEL → Footprint`)**: Interactive Bid×Ask cells with stacked imbalance highlights, absorption badges, bar delta footer, and **`POC / VAH / VAL / HVN / LVN`**.
- **SQLite Database Migration v1 → v2 (`AbhiDatabase.kt`)**: Adds `multi_ex_trades` (unique dedup index), `exchange_health`, `v7_decisions`, and `journal_entries`.
- **15/15 Passing Automated Tests**: Full unit + widget validation (`v6_engines_test.dart`, `v7_terminal_test.dart`, `widget_test.dart`) + 6/6 live BTC exchange HTTP 200 verification.

## Previous Releases
- v6.0.0: [AbhiBitcoin-v6.0.0-arm64.apk](https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v6.0.0-arm64.apk) · [AbhiBitcoin-v6.0.0-armv7.apk](https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v6.0.0-armv7.apk)
- v5.0.0: [AbhiBitcoin-v5.0.0-arm64.apk](https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v5.0.0-arm64.apk) · [AbhiBitcoin-v5.0.0-armv7.apk](https://raw.githubusercontent.com/abhiy/pulseglass-releases/main/AbhiBitcoin-v5.0.0-armv7.apk)
