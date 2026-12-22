# unopim/unopim

> **Product information management** (PIM and DAM) on Laravel, with an AI agent.

## The problem
Product sheets scattered across spreadsheets diverge from one sales channel to another.

## What it actually does
Centralises products, attributes, languages, currencies and channels, with versions.
Imports and exports CSV, XLSX and ZIP, exposes a REST API and webhooks.
Generates content, images and translations through AI providers that you configure.
A conversational agent searches and edits products.

## How it is wired
```mermaid
flowchart TD
  web["public/index.php"] --> boot["bootstrap/app.php"]
  api["routes/api.php"] --> mod["packages/Webkul"]
  boot --> mod
  ai["config/ai.php"] --> mod
  mod --> db["database/migrations"]
  compose["compose.yaml"] --> web
```

## Trying it
```bash
curl -O https://raw.githubusercontent.com/unopim/unopim/3.x/compose.yaml
docker compose up -d
```

## Cost and gotchas
Without Docker: PHP 8.4, Composer and MySQL, MariaDB or PostgreSQL. The AI features consume your API keys; some connectors are paid.
Without a queue worker, imports, webhooks and AI tasks do not run.

## What it is not
Not an online shop: it feeds channels such as Shopify or Bagisto.
The scaling figures come from the vendor.

## Alternatives
No competing PIM named in the README.

## For you
Skip unless you have an e-commerce assignment with a catalogue to enrich with AI: it is a PHP business product, not a data building block.
