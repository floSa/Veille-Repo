# kailong321200875/vue-element-plus-admin

> **Admin interface template in Vue 3 and Element Plus**, for web developers.

## The problem
Every back office redoes routes, sessions, layouts, forms and translations before the first business screen.

## What it actually does
Routes provided by the API, four layouts, mobile mode, themes and languages.
pnpm workspace with shared packages (components, CRUD and form hooks, request client).
Built-in mock API, VitePress documentation.

## How it is wired
```mermaid
flowchart TD
  WS["pnpm-workspace.yaml"] --> AD["apps/admin"]
  DOC["apps/docs"] --> AD
  AD --> CP["packages/components"]
  AD --> HK["packages/hooks"]
  AD --> RQ["packages/request"]
  AD --> ST["packages/styles"]
```

## Trying it
```bash
git clone --branch master --single-branch https://github.com/kailong321200875/vue-element-plus-admin.git
cd vue-element-plus-admin
pnpm install
pnpm dev:admin
```

## Cost and gotchas
Node 20.19 or later and pnpm. Demo credentials `admin`/`admin`. The mock API is also shipped in production if `VITE_USE_MOCK=true`.

## What it is not
Not a complete back office: the business logic, server and permission checks remain to be written. The packages are not published on npm.

## Alternatives
None named in the README.

## For you
Skip, unless you have to build an admin console for a model in production: otherwise too much front end for your needs.
