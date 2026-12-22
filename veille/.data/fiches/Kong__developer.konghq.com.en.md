# Kong/developer.konghq.com

> **Sources of the Kong documentation site**, for contributors to the documentation of its products.

## The problem
The documentation of many products and plugins must stay consistent with their schemas.
Writing it without generation or verification makes it drift.

## What it actually does
Jekyll generates the site from app/: plugins, guides and references, fed by schemas and API specifications.
Vite and Tailwind produce the assets.
Tools check links and examples, then Netlify publishes.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> JK["jekyll.yml"]
  MK --> VITE["vite.config.ts"]
  API["api-specs"] --> PLG["app/_kong_plugins"]
  SCH["app/_schemas"] --> PLG
  JK --> NET["netlify.toml"]
  AT["tools/automated-tests"] --> HOW["app/_how-tos"]
```

## Trying it
```bash
make install
cp .env.example .env
make run
```

## Cost and gotchas
mise and libyaml required. Full generation is long: limit it with KONG_PRODUCTS. OAS pages require VITE_PORTAL_API_URL.

## What it is not
It is not the Kong gateway.
It is not a generic documentation generator.

## Alternatives
No alternative named in the README.

## For you
Skip as a repository: if you use Kong AI Gateway, read the published site rather than its sources.
