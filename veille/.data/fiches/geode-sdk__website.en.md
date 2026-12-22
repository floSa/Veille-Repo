# geode-sdk/website

> **SvelteKit site for Geode**, a mod platform for Geometry Dash, for players and developers.

## The problem
Players need to find mods and their authors, and developers need to log in.
An API alone is not enough for that use.

## What it actually does
Lists mods and developers by querying the Geode API, with detail pages.
Handles GitHub login.
Can cache some data in Redis on the server side, disabled by default.

## How it is wired
```mermaid
flowchart TD
  LAY["+layout.svelte"] --> MODS["routes mods"]
  LAY --> DEVS["routes developers"]
  LAY --> LOG["login/github"]
  MODS --> API["lib api/models"]
  DEVS --> API
  API --> SRV["server/redis.ts et cache.ts"]
```

## Trying it
```bash
npm install
npm run dev
npm run build
npm run preview
```

## Cost and gotchas
Node required. By default the site queries api.geode-sdk.org; Redis is optional. No licence declared.

## What it is not
It is neither the mod loader nor the API itself.
It is not a royalty-free template.

## Alternatives
No alternative named in the README.

## For you
Skip: a site for a modding community, with nothing for data or AI work.
