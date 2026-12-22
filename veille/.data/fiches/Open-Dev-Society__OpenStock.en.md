# Open-Dev-Society/OpenStock

> Self-hostable **stock tracking web application**, with alerts and news digests.

## The problem
Market platforms offering tracking, charts and alerts are often paid.

## What it actually does
Dashboard over seven markets, TradingView charts, watchlist and email alerts.
Finnhub data, Better Auth accounts on MongoDB, Inngest background jobs.
Weekly summary written by a model (Gemini, MiniMax or Siray).

## How it is wired
```mermaid
flowchart TD
  U["utilisateur"] --> S["SearchCommand.tsx"]
  S --> F["finnhub.actions.ts"]
  U --> A["auth.actions.ts"]
  A --> M["MongoDB"]
  A --> I["Inngest"]
  I --> Fn["functions.ts"]
  Fn --> E["nodemailer"]
```

## Trying it
```bash
git clone https://github.com/Open-Dev-Society/OpenStock.git
cd OpenStock
npm ci
npm run dev
```

## Cost and gotchas
Finnhub key, MongoDB and `BETTER_AUTH_SECRET` required; Inngest, Gmail and AI keys optional. AGPL-3.0.

## What it is not
Not a broker or financial advice; data may be delayed.
The default mode refreshes prices every hour.

## Alternatives
not documented

## For you
Skip: a consumer stock tracking product, only of interest as a Next.js architecture example.
