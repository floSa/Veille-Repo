# wangzhe3224/awesome-systematic-trading

> Annotated list of libraries, tools and resources for quantitative trading, for those building strategies.

## The problem
Backtesting, algorithmic trading and quantitative research tools are scattered and hard to compare.

## What it actually does
Thematic directory: AI-driven trading systems, backtesting and live trading frameworks (event-driven or vectorized), crypto focus, ML and reinforcement learning, alpha collections, core components (computation, data). A separate file is dedicated to crypto. It is not a trading engine.

## How it is wired
```mermaid
flowchart TD
  R["Lecteur"] --> C["Readme.md : catalogue principal"]
  C --> X["crypto_focus.md"]
  C --> B["Backtest and Live Trading"]
  C --> A["Alpha Collections"]
  C --> I["AI Trading Systems"]
  C --> F["Fundamental Libraries"]
```

## Trying it
No command: open Readme.md and pick a section.

## Cost and gotchas
Free. The listed projects have their own licenses, API keys or broker accounts; some are flagged "unmaintained" by the author, others are commercial or closed.

## What it is not
Not trading code nor investment advice. Several entries are recent products with unverified performance claims.

## Alternatives
No alternative named in the README.

## For you
Watch: useful as a map for backtesting and applied ML in finance (vectorbt, Qlib, FinRL are in it), without expecting a proven selection.
