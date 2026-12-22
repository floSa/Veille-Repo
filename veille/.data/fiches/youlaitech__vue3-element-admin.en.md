# youlaitech/vue3-element-admin

> **Admin console template** with Vue 3, TypeScript and Element Plus, documented in Chinese.

## The problem
Every back office rebuilds permissions, dynamic routes, layout and CRUD.
It is repetitive work before the first business feature.

## What it actually does
Routes and buttons filtered by role, multi-tenant, i18n, dark mode, code generator.
Views call `src/api` through `request.ts`, which refreshes the token.
Mocks let you work without a server; nine compatible backends exist separately.

## How it is wired
```mermaid
flowchart TD
  M["src/main.ts"] --> G["router/guards.ts"]
  G --> P["stores/permission.ts"]
  P --> L["BaseLayout.vue"]
  L --> V["views/system/user"]
  V --> A["src/api"]
  A --> R["utils/request.ts"]
  K["mock/"] -.-> R
```

## Trying it
```bash
git clone https://gitee.com/youlaiorg/vue3-element-admin.git
cd vue3-element-admin
npm install --global pnpm@10.34.5
pnpm install
pnpm run dev
```

## Cost and gotchas
Node 24 and pnpm 10.34.5 are required.
By default the front end talks to an online API: enable `VITE_MOCK_ENABLED` or point to your own backend.

## What it is not
It is not a backend: you have to deploy one.
The documentation is in Chinese; the demo credentials must be changed.

## Alternatives
- vue3-element-template: lightweight version.
- vue3-naiveui-admin: same idea with Naive UI.

## For you
Worth watching as a base for a back office around a model service, if you accept documentation in Chinese.
