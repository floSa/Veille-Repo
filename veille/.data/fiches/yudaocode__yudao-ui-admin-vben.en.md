# yudaocode/yudao-ui-admin-vben

> **Vue 3 admin console** in Chinese, front end of the Yudao rapid development platform.

## The problem
Hand-building the permission, workflow and management screens of a business application is slow.

## What it actually does
pnpm monorepo based on vue-vben-admin, available in Ant Design Vue, Element Plus, Naive UI and TDesign variants. Screens for users, roles, tenants, workflows, payments, reports, ERP, CRM, AI and IoT. The logic lives in a separate Java backend.

## How it is wired
```mermaid
flowchart TD
  TB["turbo.json"] --> VT["internal/vite-config/"]
  VT --> AN["apps/web-antd/"]
  AN --> EF["packages/effects/"]
  EL["apps/web-ele/"] --> EF
  EF --> CO["packages/@core/"]
  EF --> LO["packages/locales/"]
```

## Trying it
No command documented in the README, which refers to a getting-started documentation.

## Cost and gotchas
Node 22.18 or later and pnpm 11 are mandatory. Without the Spring Boot or Spring Cloud backend, the screens are useless.

## What it is not
Not a standalone application. Documentation mostly in Chinese.

## Alternatives
None cited in the README.

## For you
Skip it: this is full-stack Java and Vue enterprise management, far from data and MLOps.
