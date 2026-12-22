# imdap/ruoyi-plus-vben5

> **Vue admin front end** for the RuoYi-Vue-Plus backend, aimed at developers.

## The problem
An admin backend needs a complete interface: menus, permissions, tenants.

## What it actually does
Interface based on Vben 5 and antdv-next, with optional RSA encryption of exchanges.
The `apps/web-antd` application assembles shared packages, built via Turbo.
Docker and nginx deployment files are provided.
The branch targets the `v5` backend, not `v6`.

## How it is wired
```mermaid
flowchart TD
  TB["turbo.json"] --> WA["apps/web-antd"]
  WA --> EF["packages/effects"]
  EF --> CO["packages/@core"]
  WA --> ST["packages/stores"]
  WA --> VC["internal/vite-config"]
  DP["scripts/deploy"] --> WA
```

## Trying it
```bash
git clone https://github.com/imdap/ruoyi-plus-vben5.git
cd ruoyi-plus-vben5
pnpm install
pnpm dev:antd
pnpm build:antd
```

## Cost and gotchas
Node above 22.16 and pnpm mandatory; RuoYi-Plus Java backend required.
Change the RSA keys and the demo account; documentation in Chinese.

## What it is not
Not the backend. Not to be used for a new v6 project, as it is incompatible.

## Alternatives
- bell-plus: v6 version under development, not recommended for new projects.

## For you
Skip: an admin interface tied to a specific Java backend, with nothing for data.
