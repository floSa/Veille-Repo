# Bootstrap-Academy/frontend

> **Nuxt interface** of the Bootstrap Academy learning platform, for its contributors.

## The problem
The course platform needs a web interface for the catalogue, lessons and purchases.

## What it actually does
Displays pages and layouts, protected by middleware.
Feeds the course catalogue through composables and utilities.
Runs activities through a lesson protocol engine validated by schemas.
Documents purchase and withdrawal terms.

## How it is wired
```mermaid
flowchart TD
  APP["app.vue"] --> LAY["layouts/default.vue"]
  LAY --> PG["pages/learn.vue"]
  MW["middleware/auth.ts"] --> PG
  PG --> CO["components/learning"]
  CO --> LP["lesson-protocol/engine.ts"]
  LP --> SCH["schemas"]
```

## Trying it
```bash
npm ci
npm run dev
```

## Cost and gotchas
Exact Node version pinned in `.node-version`. Separate accounts for test and production.
The backend is not in this repository; AGPL-3.0 to comply with.

## What it is not
Not a standalone learning platform: it is only the front end.
General issues go to the main repository.

## Alternatives
None cited in the README.

## For you
Skip: a front end tied to a specific service; the lesson protocol is the only part worth reading out of curiosity.
