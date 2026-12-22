# hack-gpon/hack-gpon.github.io

> **Community wiki** for accessing and configuring GPON, XGS-PON and EPON fiber ONT modules.

## The problem
Information on operators' optical boxes is scattered and poorly documented.

## What it actually does
Publishes per-device sheets in Markdown, with serial logs and resources on the standards.
The sidebar is generated from the front matter by `pages.ts`.
Vue components add calculators, CRC checkers and firmware lists.

## How it is wired
```mermaid
flowchart TD
  ONT["ont/"] --> PG[".vitepress/pages.ts"]
  XGS["ont-xgs/"] --> PG
  SD["ont/serial_dump"] --> MD[".vitepress/markdown.ts"]
  PG --> CFG[".vitepress/config.mts"]
  MD --> CFG
  CFG --> LY["theme/Layout.vue"]
  LY --> CP["theme/components"]
```

## Trying it
```bash
npm ci
npm run dev
npm run build
docker compose up
```

## Cost and gotchas
Node 22 or Docker. Modifying an ONT can render it unusable or breach the operator contract.
Some sheets are incomplete according to the list of open tasks.

## What it is not
Neither modification software nor official support from manufacturers.

## Alternatives
None named in the README.

## For you
Skip: a home fiber networking topic, unrelated to data or MLOps.
