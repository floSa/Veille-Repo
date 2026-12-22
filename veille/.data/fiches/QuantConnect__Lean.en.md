# QuantConnect/Lean

> Event-driven **algorithmic trading engine** for backtests and live execution, aimed at quants.

## The problem
Building a realistic backtest and then moving it to production requires a lot of plumbing.

## What it actually does
The engine assembles pluggable components, streams market data to the algorithm and routes orders to a broker.
Strategies are written in C# or Python, with options, futures and alternative data.
The `lean` CLI runs research, backtest, optimization and live in Docker.

## How it is wired
```mermaid
flowchart TD
  A["Engine.cs"] --> S["BrokerageSetupHandler.cs"]
  A --> D["Data Feed"]
  S --> Al["Trading Algorithm"]
  D --> Al
  Al --> T["BrokerageTransactionHandler.cs"]
  T --> B["Brokerage Adapter"]
  T --> P["SecurityPortfolioManager.cs"]
```

## Trying it
```bash
pip install lean
lean project-create
lean backtest
```

## Cost and gotchas
Free under Apache-2.0; QuantConnect's data and cloud services may be paid, to be checked. Docker required for the CLI.

## What it is not
Not a source of profitable strategies, nor financial advice.
The engine is in C#: debugging it locally requires the dotnet 10 SDK.

## Alternatives
not documented

## For you
Keep an eye on it: a good field of application for models on financial time series, only if you work in finance.
