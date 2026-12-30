# Abhi Bitcoin — Android APK Downloads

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
