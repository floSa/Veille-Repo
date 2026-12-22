# yuqing2026/ruoyi-office-vben

> **The Vue 3 front end of a business management platform** for SMEs (OA, CRM, ERP, HR).

## The problem
SMEs multiply separate tools whose data do not communicate.

## What it actually does
The repository contains the front end based on Vben Admin, available as several applications depending on the UI library, with shared packages and a Turbo build. The Spring Cloud back end described in the README (workflow, AI, multi-tenant) is not in this tree.

## How it is wired
```mermaid
flowchart TD
  ANTD["web-antd"] --> EFF["packages/effects"]
  ELE["web-ele"] --> EFF
  EFF --> CORE["packages/@core"]
  ANTD --> VITE["internal/vite-config"]
  TURBO["turbo.json"] --> ANTD
  DEP["scripts/deploy"] --> ANTD
```

## Trying it
```bash
cd ruoyi-office-vben
pnpm install
npm run dev:antd
```

## Cost and gotchas
The back end requires JDK 17/21, MySQL, Redis and Nacos. The Chinese README pushes you to contact the author on WeChat; the clone URL is a placeholder (`your-org`).

## What it is not
It is not a complete system on its own. The advertised gains are not backed by any measurement.

## Alternatives
No alternative named in the README.

## For you
Skip: business management software with no demonstrable data or AI value in this front-end repository.
