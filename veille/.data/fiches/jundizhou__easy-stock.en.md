# jundizhou/easy-stock

> Investment workstation for Chinese stocks, mixing market data and AI analysis.

## The problem
Stock terminals display prices and volumes, but not the market structure nor the evidence behind a decision.

## What it actually does
Aggregates quotes, themes, limit-ups and news from Chinese sources. Provides multi-level per-stock research, a portfolio inspection scored on four axes, a proposed optimization, and an automatic synthesis of authors' opinions. Data and histories stay local.

## How it is wired
Simplified diagram based on the sheet, no diagram supplied.
```mermaid
flowchart LR
  A["Sources de marché"] --> B["API locale Go"]
  B --> C["Services de domaine"]
  C --> D["SQLite"]
  B --> E["Agent Hermes / Codex"]
  E --> F["Interface React (Electron)"]
```

## Trying it
Installer from GitHub Releases: no command documented in the excerpt; pointer to the user guide and the developer documentation.

## Cost and gotchas
API key from a model provider (OpenAI, DeepSeek, Qwen, Moonshot, Anthropic) at your expense. PolyForm Noncommercial license: any commercial use is forbidden without agreement. The README states that this is not investment advice.

## What it is not
Neither free software in the OSI sense, nor a trading bot: it buys nothing. Focused on the Chinese A-share market.

## Alternatives
No alternative named in the README.

## For you
Ignore: Chinese finance topic, non-commercial license and single maintainer; only the agent plus SQLite architecture offers a little to study.
