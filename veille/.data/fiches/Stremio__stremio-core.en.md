# Stremio/stremio-core

> **Rust engine shared** by the Stremio applications, for client or addon developers.

## The problem
Duplicating a media player's logic on every platform multiplies bugs.

## What it actually does
Handles profile, library, addon protocol, playback and deep links.
Elm-inspired architecture: actions, models, effects through an `Env` trait.
`stremio-core-web` exposes it as WASM.

## How it is wired
```mermaid
flowchart TD
  UI["UI plateforme"] --> W["stremio-core-web"]
  W --> R["src/runtime"]
  R --> M["src/models"]
  M --> T["src/types"]
  M --> A["src/addon_transport"]
  A --> X["Addons distants"]
```

## Trying it
```bash
cargo test
cargo build
```

## Cost and gotchas
Rust 1.77 or later.
The analytics module is enabled by a compile option.

## What it is not
It is not an application: no interface here, and no hosted content.

## Alternatives
None named in the README.

## For you
Skip it unless you care about an Elm architecture in Rust: no data use.
