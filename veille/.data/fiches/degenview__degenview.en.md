# degenview/degenview

> Rust desktop app, a free alternative to TradingView, with Pine Script v6 executed locally.

## The problem
TradingView requires an account and a subscription, and your scripts, alerts and portfolios live on their servers.

## What it actually does
Charts for crypto, stocks, forex and prediction markets, 18 chart types, more than 80 drawing tools, more than 25 indicators. Runs Pine Script v6 locally, with a debugger. Alerts, paper trading, portfolios, optional MCP server. Data stored on your machine.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.

```mermaid
flowchart LR
    D["Sources de marché"] --> C["Graphiques"]
    C --> P["Pine Script local"]
    C --> A["Alertes"]
    C --> T["Trading papier"]
    M["Serveur MCP local"] --> C
```

## Trying it
```bash
brew install --cask degenview/degenview/degenview
flatpak install --user DegenView-<tag>-linux-<x64|arm64>.flatpak
flatpak run es.nico.degenview
```

## Cost and gotchas
Free. Some sources require a key (Oanda, Tiingo, Alpaca); the AI assistant uses your own key. Unsigned Windows installer. Build: see BUILDING.md.

## What it is not
Not a real trading tool: trading is simulated. Not affiliated with TradingView. Some data is delayed by 15 minutes.

## Alternatives
TradingView, named as the tool being replaced.

## For you
Watch: useful for visualizing financial series and scripting locally, but outside the direct data/AI scope.
