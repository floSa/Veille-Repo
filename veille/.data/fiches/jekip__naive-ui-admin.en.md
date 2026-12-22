# jekip/naive-ui-admin

> **Admin interface template** in Vue 3, Naive UI and TypeScript, for front-end developers.

## The problem
Every back office rewrites menus, permissions, tables and forms.

## What it actually does
Provides wrapped Table and Form components, dynamic menus, button-level permissions, themes and Chinese/English bilingualism.
Data simulated by a mock, which can be disabled to plug in a backend.
Size budget checked in CI.

## How it is wired
```mermaid
flowchart TD
  M["src/main.ts"] --> R["router/index.ts"]
  R --> G["guards.ts"]
  G --> U["store/modules/user.ts"]
  M --> V["src/views/"]
  V --> A["src/api/"]
  A --> H["utils/http/alova"]
  H --> K["mock/"]
```

## Trying it
```bash
git clone https://github.com/jekip/naive-ui-admin.git
cd naive-ui-admin
pnpm install
pnpm run dev
```

## Cost and gotchas
MIT, usable commercially; Node 20.19 and pnpm 10. The closed commercial editions are sold separately.

## What it is not
No backend: the data is simulated.
The business pages are not translated; version 3 contains breaking changes.

## Alternatives
not documented in the README.

## For you
Skip unless you have to build a Vue back office; for a data demo, a Python tool will be faster.
