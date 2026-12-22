# HalseySpicy/Geeker-Admin

> **Admin interface template in Vue 3, TypeScript, Vite and Element Plus.**

## The problem
Every back office asks again for tables, dynamic routes and permissions.

## What it actually does
Provides a ProTable component configurable by columns, dynamic routes, button-level permissions, themes, i18n and a wrapped Axios. The backend is entirely mocked.

## How it is wired
```mermaid
flowchart TD
  main["main.ts"] --> router["routers/index.ts"]
  router --> dyn["dynamicRouter.ts"]
  dyn --> store["auth.ts"]
  main --> app["App.vue"]
  app --> layout["layouts"]
  layout --> views["views"]
  views --> pro["ProTable"]
  views --> api["api/index.ts"]
```

## Trying it
```bash
git clone https://github.com/HalseySpicy/Geeker-Admin.git
pnpm install
pnpm dev
```

## Cost and gotchas
Free, MIT. The mocked backend has to be replaced. The React version is paid. Documentation in Chinese.

## What it is not
Not a complete application: neither server nor database.

## Alternatives
No alternative named in the README.

## For you
Skip unless you have a Vue back office to build; for a data dashboard, a Python tool will be more direct.
