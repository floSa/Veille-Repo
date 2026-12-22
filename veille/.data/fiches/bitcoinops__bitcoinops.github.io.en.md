# bitcoinops/bitcoinops.github.io

> **Source of the Bitcoin Optech site, newsletters and technical sheets, for engineers in the field.**

## The problem
Bitcoin companies have to follow scattered technical developments to reduce their fees and update their systems.

## What it actually does
Jekyll site with newsletters and articles in several languages and one sheet per technical topic. Content goes through templates, then Make or Docker generates the static site and runs tests. The content is placed in the public domain.

## How it is wired
```mermaid
flowchart TD
  POSTS["_posts/"] --> LAY["_layouts/"]
  TOPICS["_topics/en/"] --> LAY
  DATA["_data/"] --> INC["_includes/"]
  INC --> LAY
  LAY --> MK["Makefile"]
  MK --> OUT["_site"]
```

## Trying it
```bash
docker compose up
make preview
make
```

## Cost and gotchas
Docker, or a Ruby installation taking 15 to 30 minutes. The preview listens on port 4000.

## What it is not
It is not Bitcoin software or a library. It is not financial advice.

## Alternatives
None named in the README.

## For you
Skip, unless you are interested in Bitcoin, as it is editorial content unrelated to data or AI.
