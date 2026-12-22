# lin-xin/vue-manage-system

> **Back-office template** with Vue 3 and Element Plus, for developers who ship interfaces quickly.

## The problem
Every admin interface asks again for login, menus, tables, charts and permissions.

## What it actually does
Provides login, dashboard, forms, charts, editors, image cropping, permissions, three-level menus and themes. Data comes from JSON mocks. Documentation in Chinese, with an English version.

## How it is wired
```mermaid
flowchart TD
  MN["src/main.ts"] --> RT["router/index.ts"]
  RT --> VW["views/dashboard.vue"]
  RT --> SY["views/system/user.vue"]
  PM["store/permiss.ts"] --> SD["sidebar.vue"]
  SY --> API["src/api/index.ts"]
  API --> RQ["utils/request.ts"]
  RQ --> MK["public/mock/user.json"]
```

## Trying it
```bash
git clone https://github.com/lin-xin/vue-manage-system.git
cd vue-manage-system
npm install
npm run dev
```

## Cost and gotchas
Free under MIT. Node 14.18+ required. Last commit in August 2024.

## What it is not
No back end: the data is fake and authentication still has to be wired up.

## Alternatives
- tsrpc-manage-system: version with server-side functions.

## For you
Skip it, since it is a frozen front-end template unrelated to data, and Streamlit is better for a prototype.
