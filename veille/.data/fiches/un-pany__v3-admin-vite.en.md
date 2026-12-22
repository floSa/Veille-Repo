# un-pany/v3-admin-vite

> **A Vue 3 back-office template** with Element Plus, for developers of administration interfaces.

## The problem
Every back office starts over on login, permissions, layouts and routing.

## What it actually does
Provides demo authentication, page-level and button-level permissions, server-driven routes.
Several themes and layouts, mobile adaptation.
Built on Vite, TypeScript, Pinia, Axios and UnoCSS.

## How it is wired
```mermaid
flowchart TD
  router["src/router"] --> pages["src/pages"]
  pages --> http["src/http/axios.ts"]
  http --> api["src/common/apis"]
  pages --> store["src/pinia/stores"]
  app["src/App.vue"] --> layouts["src/layouts"]
  app --> plugins["src/plugins"]
```

## Trying it
```bash
git clone https://github.com/un-pany/v3-admin-vite.git
cd v3-admin-vite
pnpm i
pnpm dev
```

## Cost and gotchas
Free; Node 20.19 or 22.12 minimum and pnpm 10. Paid services are offered; version 4 is no longer maintained.

## What it is not
It is not a backend: actual permissions must be checked server-side.

## Alternatives
- MobVue: template by the same author for mobile web applications.
- v3-electron-vite: Electron desktop version.

## For you
Skip, unless you need a Vue admin console around a model service.
