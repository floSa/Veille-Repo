# nicejade/wealth-tracker

> **Self-hosted application** that tracks an individual's wealth, with charts and AI advice.

## The problem
Holdings are scattered across banks, payment services and investments, with no overall view.

## What it actually does
You enter the balance of each asset; the application plots the evolution, classifies by tags and offers AI advice. Svelte client, Fastify API and SQLite database. Electron desktop version, Docker image and optional access password.

## How it is wired
```mermaid
flowchart TD
  RT["routes/Index.svelte"] --> API["helper/apis.ts"]
  API --> IDX["server/src/index.ts"]
  IDX --> AU["middleware/auth.ts"]
  AU --> CT["controllers/records.ts"]
  CT --> MD["models/records.ts"]
  DK["desktop/src/main.ts"] --> IDX
```

## Trying it
```bash
docker run -d -p 8888:8888 -v "$(pwd)/data:/app/data" nicejade/wealth-tracker:latest
```

## Cost and gotchas
Enable `ALLOW_PASSWORD` before any exposure. The AI advice goes through a third-party API. Google Analytics only activates if you supply a key.

## What it is not
Not accounting software or line-by-line expense tracking. The advice does not amount to financial advice.

## Alternatives
None cited in the README.

## For you
Skip it for professional watch; useful only for personal tracking.
