# simonlin1212/Vibe-Research

> Local research workstation for A-share, US and HK stocks: data, six-step reports, backtests, plugged into your AI.

## The problem
Following Chinese, American and Hong Kong markets means juggling sources, spreadsheets and models, with no traceability for the figures produced by an AI.

## What it actually does
Local web interface with 216 data endpoints, a six-step company research (profile, financials, expectations, valuation, risk, report) where each figure points back to evidence, a natural-language backtest, a library of PDF/Word reports, and post-close reminders. The AI is yours: a Claude Code, Codex or WorkBuddy subscription, or a Chat Completions-compatible API. Interface and docs in Chinese.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A[desktop React Vite] --> B[orchestrator]
  B --> C[validator et calc]
  B --> D[datasources 216 endpoints]
  B --> E[CLI IA ou API modèle]
  B --> F[.local rapports et preuves]
  B --> G[backtest]
```

## Trying it
```bash
git clone https://github.com/simonlin1212/Vibe-Research.git vibe-research-agent
cd vibe-research-agent
scripts/setup
scripts/start
```

## Cost and gotchas
Free but the AI is at your expense (subscription or keys). Node 22.18+ with TypeScript enabled, Python 3.11+. API models are marked as untested with real keys. Data comes from public third-party sources, sometimes late or wrong.

## What it is not
Not investment advice: no price target, no buy instruction. No order placement. Not yet validated on real Windows.

## Alternatives
No alternative cited in the README.

## For you
Worth watching: the evidence discipline (sourced figures, replayable calculations, validators) is instructive for analytical agents, but it is a Chinese product focused on equity markets, maintained by one person.
