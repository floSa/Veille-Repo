# spacebarchat/server

> **Self-hosted Discord-compatible server**, for anyone who wants their own instance.

## The problem
Discord's backend is closed: it cannot be hosted or extended.

## What it actually does
Reimplements the HTTP API, the WebSocket gateway, the CDN and the WebRTC server.
Provides an admin API, an SDK and end-to-end tests in C#.
Aims for compatibility with existing bots and clients, still partial.

## How it is wired
```mermaid
flowchart TD
  NG["nginx.conf"] --> API["src/api"]
  NG --> GW["src/gateway"]
  API --> ST["src/schemas"]
  GW --> ST
  API --> DB["src/database"]
  GW --> DB
  AD["extra/admin-api"] --> DB
```

## Trying it
No command documented in the README; installation is described in the external documentation.

## Cost and gotchas
Free but under AGPL-3.0: modifications served over a network must be published. Not all clients connect.

## What it is not
Not a Discord product.
Not full compatibility: gaps remain.

## Alternatives
No alternative named in the README for the server.

## For you
Skip: a community messaging system to run yourself, with nothing for data or AI.
