# EpicenterHQ/epicenter

> **Local-first apps** on a synced CRDT document, for those who want to keep their data.

## The problem
Syncing a local database across several devices is hard and pushes towards closed services.

## What it actually does
A database is a Yjs document replayed in memory, with synchronous reads, synced by one Cloudflare Durable Object per account and application. Monorepo with notes, Whispering dictation, Gmail and QuickBooks mirrors in SQLite.

## How it is wired
```mermaid
flowchart TD
  PKG["package.json"] --> CORE["packages/core"]
  CORE --> UI["packages/ui"]
  CORE --> AI["packages/ai"]
  UI --> WH["apps/whispering"]
  UI --> LAND["apps/landing"]
  CFG["biome.jsonc"] --> SCR["scripts"]
```

## Trying it
```bash
git clone https://github.com/EpicenterHQ/epicenter.git
cd epicenter
bun install
bun dev:honeycrisp
```

## Cost and gotchas
Bun required, Rust for the Tauri apps, Postgres and Infisical for the API. Hosted sync reads the data in clear text on the server side. Packages under AGPL-3.0.

## What it is not
Not a finished product: several folders are prototypes, and old data is not migrated.

## Alternatives
No alternative named in the README.

## For you
Watch: Whispering and the local-files approach may be useful, but the architecture is still changing a lot.
