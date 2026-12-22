# freqtrade/frequi

> Web interface for the Freqtrade trading bot, to follow trades, charts and backtests.

## The problem
Driving a trading bot from the command line makes tracking positions and reading backtests tedious.

## What it actually does
Vue application with Nuxt UI that queries Freqtrade's REST API. It displays a dashboard, trades, candlesticks and backtest results. Since version 2021.2, it is already built into Freqtrade; a separate installation is only for modifying it or hosting it apart.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> APP["src/App.vue"]
  APP --> R["src/router/index.ts"]
  R --> DASH["pages/dashboard.vue"]
  DASH --> WRAP["stores/ftbotwrapper.ts"]
  WRAP --> FTB["stores/ftbot.ts"]
  FTB --> API["composables/api.ts"]
  R --> GRAPH["pages/graph.vue"]
  GRAPH --> CC["CandleChart.vue"]
```

## Trying it
```bash
docker compose up -d
pnpm install
pnpm run dev
```

## Cost and gotchas
Free, GPL-3.0. You need an already configured Freqtrade bot with its API enabled, and must set up CORS. The container listens on port 3000.

## What it is not
It is not a trading bot: without Freqtrade, the interface displays nothing. It provides no strategy.

## Alternatives
None named in the README.

## For you
Skip it unless you already run Freqtrade, in which case the interface is included.
