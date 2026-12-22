# snakem982/Pandora-Box

> **A desktop client for the Mihomo proxy core.**

## The problem
Configuring Mihomo by hand and managing proxy subscriptions is tedious.

## What it actually does
Vue interface in Electron, backed by a Go backend.
Handles several protocols, groups rules automatically and offers a TUN mode.
Converts proxy subscriptions.

## How it is wired
```mermaid
flowchart TD
  M["src/main.ts"] --> V["src/views"]
  V --> A["src/api/index.ts"]
  A --> API["src-go/api/api.go"]
  API --> CORE["src-go/pandora/core.go"]
  E["src-electron/admin.ts"] --> G["src-go/main.go"]
  G --> API
```

## Trying it
```bash
npm install
npm run package
npm run make
npm run start
```

## Cost and gotchas
You need your own servers or subscriptions. Building requires Node 22.17+ and Go 1.24+.

## What it is not
It is not a VPN or proxy server provider.

## Alternatives
None named in the README.

## For you
Skip at work, since a TUN-mode proxy on a work computer raises a network policy problem.
