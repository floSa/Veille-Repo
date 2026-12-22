# jumpserver/lina

> **Vue web interface** of the JumpServer access bastion, for its developers.

## The problem
The JumpServer bastion needs a frontend to manage access.

## What it actually does
Vue and Element UI frontend: router protected by guards, views inside a layout.
Built with Vite, served by nginx under `/ui/`.
Targets Chrome and Edge 109+, Firefox 115+, Safari 16+.

## How it is wired
```mermaid
flowchart TD
  A["index.html"] --> B["src/main.js"]
  B --> C["src/guards.js"]
  C --> D["src/router"]
  D --> E["src/layout"]
  E --> F["src/views"]
  G["vite.config.js"] --> B
  H["Dockerfile et nginx.conf"] --> G
```

## Trying it
```bash
corepack enable
yarn install
yarn serve
yarn build:prod
```

## Cost and gotchas
Node 24, yarn 4 and a JumpServer API server already running. README in Chinese.

## What it is not
It is not the bastion itself, only its interface.

## Alternatives
None named in the README.

## For you
Skip unless you operate JumpServer and want to adapt its interface.
