# Tencent/tdesign-vue-next-starter

> Vue 3 admin interface **template** with TDesign, for front-end teams.

## The problem
Setting up a back office means rewiring routing, state, theme and standard pages on every project.
This base provides them already assembled.

## What it actually does
A Vue 3, Vite, Pinia and TypeScript project with ready pages: dashboard, forms, lists, login.
`permission.ts` filters routes according to the store, calls go through an Axios client.
Data is mocked in development; theme and dark mode are configurable.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.ts"] --> ROUT["src/router/index.ts"]
  PERM["src/permission.ts"] --> ROUT
  PERM --> STORE["src/store/modules"]
  ROUT --> PAGES["src/pages"]
  PAGES --> API["src/api"]
  API --> REQ["src/utils/request"]
  REQ --> MOCK["mock/index.ts"]
```

## Trying it
```bash
npm i tdesign-starter-cli@latest -g
td-starter init
npm install
npm run dev
```

## Cost and gotchas
Free, Node required. The displayed data is fictitious: you must plug in your own API in place of the mock.

## What it is not
It is not a component library: that is TDesign, of which this repository is a typical use.
No server or real authentication is provided.

## Alternatives
Not documented in the README.

## For you
Skip it unless you need a Vue back office: to expose a model, this template requires front-end work outside your job.
