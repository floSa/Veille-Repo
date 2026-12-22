# wealthfolio/wealthfolio

> Local **wealth tracking**: investments, spending and simulations, for privacy-conscious individuals.

## The problem
Online aggregators keep your financial data on their servers.

## What it actually does
Calculates time-weighted and money-weighted returns, manages budgets and goals.
AI assistant with a local model or your key, and agent access via MCP.
Desktop and mobile applications, or a self-hosted web server; extension system.

## How it is wired
```mermaid
flowchart TD
  FE["apps/frontend"] --> TA["apps/tauri"]
  FE --> SV["apps/server"]
  TA --> CO["crates/core"]
  SV --> CO
  CO --> ST["crates/storage-sqlite"]
  CO --> AI["crates/ai"]
  AI --> AT["crates/agent-tools"]
```

## Trying it
```bash
docker pull wealthfolio/wealthfolio:latest
pnpm install --frozen-lockfile
pnpm tauri dev
```

## Cost and gotchas
Free with manual entry and CSV; Connect bank synchronisation on subscription.
In web mode, set WF_SECRET_KEY and a password or OIDC.

## What it is not
Not a broker: synchronisation is read-only and optional.

## Alternatives
None named in the README.

## For you
Watch: a good model of a local application with audited MCP, and a personal tool if you invest.
