# aukspot/dles

> **Web catalogue** of more than 700 daily games inspired by Wordle, with favorites and categories.

## The problem
Daily games are scattered across hundreds of sites.
It is hard to find new ones or keep up your habits.

## What it actually does
Lists games in 17 categories, with favorites, random pick and hiding.
The yaml records are transformed by Python scripts, displayed by a SvelteKit app and compiled into a static site.
A Cloudflare worker handles polls.

## How it is wired
```mermaid
flowchart TD
  DAT["data/dles yaml"] --> PY["src/python generate.py"]
  PY --> LIB["src/lib stores.js"]
  LIB --> RTE["src/routes"]
  CFG["svelte.config.js"] --> RTE
  RTE --> DOCS["docs build statique"]
  WK["workers/poll-api.js"] --> DOCS
```

## Trying it
```bash
npm install
npm run dev
npm run build
```

## Cost and gotchas
Free, no account. GPL-3.0 license to be respected if you reuse the code.
The site uses Umami and Google Analytics.

## What it is not
It is not a game engine: the games are listed external sites.
The quality and availability of each are not guaranteed.

## Alternatives
No alternative named in the README.

## For you
Skip: an entertainment directory; only the yaml-to-static-site pipeline is a commonplace idea to keep.
