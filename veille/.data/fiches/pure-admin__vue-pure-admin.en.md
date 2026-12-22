# pure-admin/vue-pure-admin

> **Admin interface template** in Vue 3 and Element Plus, for front-end teams.

## The problem
Building a back office means redoing navigation, permissions, tables and charts every time. This template ships them already assembled.

## What it actually does
Vue 3, Vite, TypeScript, Pinia and Tailwindcss single-page application, with routes, store, API calls, plugins (Element Plus, ECharts, i18n, vxeTable) and directives. A slimmed-down version is recommended for real projects. Documentation in Chinese.

## How it is wired
```mermaid
flowchart TD
  I["index.html"] --> M["src/main.ts"]
  M --> R["src/router"]
  M --> S["src/store"]
  M --> P["src/plugins"]
  R --> V["src/views"]
  L["src/layout"] --> V
  A["src/api"] --> V
```

## Trying it
```bash
git clone https://github.com/pure-admin/vue-pure-admin.git
cd vue-pure-admin
pnpm install
pnpm dev
```

## Cost and gotchas
Free under MIT. Requires Node and pnpm; paid advanced services seem to be offered separately (not documented here).

## What it is not
It is not a back end: data and authentication are still yours to build. The full version ships many demos you will need to remove.

## Alternatives
Not documented.

## For you
Skip unless you need a Vue back office, because a data profile prototypes interfaces faster in Python.
