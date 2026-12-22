# lineofflight/frankfurter

> Exchange rate **API** sourced from central banks, for developers and analysts.

## The problem
Reliable and historical exchange rates are scattered across central banks, each with its own format.

## What it actually does
Serves more than 200 currencies from more than 100 official sources, updated daily, with history going back to 1948.
Blends the sources or queries a specific provider, and exposes the available coverage.
Public API or self-hosted Docker instance with an SQLite database.

## How it is wired
```mermaid
flowchart TD
  CR["config.ru"] --> AP["lib/app.rb"]
  AP --> VE["lib/versions v1 et v2"]
  VE --> BC["lib/base_conversion.rb"]
  TK["lib/tasks"] --> PV["lib/provider"]
  PV --> DB["base SQLite"]
  VE --> DB
```

## Trying it
```bash
docker run -d --init -p 8080:8080 lineofflight/frankfurter
```

## Cost and gotchas
Free. Without a mounted volume, the database is ephemeral and the initial backfill leaves empty responses.
Some providers ask for a free, optional key.

## What it is not
Not real-time quotes or tradable market prices.
The advertised coverage may have gaps.

## Alternatives
None named in the README.

## For you
Adopt it to convert currencies in a data pipeline: official sources, no key, self-hostable.
