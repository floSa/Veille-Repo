# Rule-34/App

> **Progressive web app for browsing booru-type adult content sites.**

## The problem
The various boorus each have their own interface, poorly suited to mobile.

## What it actually does
Aggregates several sources behind a single navigation with tag search, on any modern browser. A premium option syncs data through PocketBase. Nuxt 4 application.

## How it is wired
```mermaid
flowchart TD
  PG["posts/[domain]/[tag].vue"] --> PC["PostComponent.vue"]
  PG --> BL["useBooruList.ts"]
  DB["premium/dashboard.vue"] --> CS["usePremiumCloudSync.ts"]
  CS --> RP["PremiumCloudRepository.ts"]
  RP --> PB["usePocketbase.ts"]
  NX["nuxt.config.ts"] --> CSP["config/csp.ts"]
```

## Trying it
```bash
cp .example.env .env
pnpm install
pnpm dev
```

## Cost and gotchas
Development with Node 24 and pnpm 11.2.2 or later, clone with submodules. Explicit adult content: not to be opened on a work machine.

## What it is not
Does not store the content: it goes through an API to the boorus. It is not a dataset.

## Alternatives
None cited in the README.

## For you
Skip: adult content unrelated to a data, AI or MLOps profile.
