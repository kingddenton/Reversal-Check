# Reversal-Check

A browser-based Binance USDⓈ-M USDT perpetual RSI admission and MACD flip monitor.

## Run it
Open `index.html` in a modern browser, or enable GitHub Pages for this repository using **Settings → Pages → Deploy from a branch → main → /(root)**.

## Current first-pass behavior
- Scans up to 20 eligible USDT perpetual pairs by 24-hour quote volume.
- Requires at least $2,000,000 in 24-hour quote volume.
- RSI admission checks 1m, 3m, 5m, 15m, 30m, 1h, 2h and 4h. Each timeframe has editable bullish and bearish RSI thresholds (defaults 70 and 30).
- OI qualification uses a configurable absolute percentage-change threshold (default 0.5%) over locally sampled 1m, 5m, 15m or 30m windows. Either direction qualifies.
- A coin is admitted when RSI, OI and 24-hour volume gates all pass, then remains qualified for 24 hours. Active qualifications persist in browser local storage.
- MACD histogram flips are monitored for qualified coins. Default timeframe is 1m; timeframe and 12,26,9 parameters are editable.
- Three separate alert panels: RSI, bullish MACD flips and bearish MACD flips.
- Alert rows use one line: `COIN — TIMEFRAME — VALUE`. Values strictly above 88 are highlighted red.
- Each alert expires after 5 minutes; each panel holds at most 40 entries.
- Diagnostic monitor allows a symbol to be tracked once without automatically qualifying it.

## Data-source note
Live ticker and kline data use Binance USDⓈ-M market WebSocket streams. Binance's public open-interest snapshot endpoint is REST, not a public OI WebSocket stream, so OI is sampled using REST at the configured interval (default 10 seconds). The rolling 1m/5m/15m/30m OI comparisons are calculated from those snapshots.

## Important
This is a first implementation pass. The browser must remain open for live monitoring. Settings and qualified-coin expiry state are stored locally in that browser. No trading orders are placed.
