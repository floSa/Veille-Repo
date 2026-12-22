# hzm0321/real-time-fund

> **Chinese web application** for live tracking of fund estimates and their main holdings.

## The problem
A saver in Chinese funds only sees the official value after market close.
Tracking the ten largest positions and one's portfolio requires several sites.

## What it actually does
It queries public interfaces over JSONP (Tiantian, Eastmoney, Tencent), displays the estimate, holdings, gains, transactions and investment plans.
State stays in `localStorage`, with optional sync through Supabase and a `jgb` CLI.

## How it is wired
```mermaid
flowchart TD
  main["page.jsx"] --> data["fund.js"]
  data --> src["interfaces publiques"]
  main --> sync["useSyncManager.js"]
  sync --> store["storageStore.js"]
  sync --> sb["Supabase"]
```

## Trying it
```bash
npm install
cp env.example .env.local
npm run dev
docker pull hzm0321/real-time-fund:latest
npm install -g @jigubao/cli
```

## Cost and gotchas
Free; sync requires a Supabase project, and OCR of screenshots an AINX key.
The data comes from public interfaces that can change or lag.

## What it is not
It is not investment advice, and the estimates are not the official values.
The interface and sources target the Chinese market.

## Alternatives
Not documented: the README names no competitor.

## For you
Ignore unless you hold Chinese funds, since nothing here is reusable in data or MLOps beyond JSONP to public interfaces.
