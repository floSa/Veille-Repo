# freenet/web

> **Code of the freenet.org site** (Hugo) and of the Ghost Keys Rust crates, for contributors.

## The problem
The Freenet project has to publish its site and issue verifiable Ghost Keys.

## What it actually does
`hugo-site` generates the static site.
`gklib` holds the cryptography, `gkwasm` serves it to the browser, `gkverify` only verifies, inside Freenet contracts.
An API (Axum judging from context, spelled "Axom" in the README) creates new keys, and a command-line tool uses them.

## How it is wired
```mermaid
flowchart TD
  A["hugo-site/content"] --> B["themes/freenet/layouts"]
  C["rust/gklib"] --> D["rust/gkverify"]
  C --> E["rust/gkwasm"]
  E --> A
  F["rust/cli"] --> C
  G["rust/api/src/routes.rs"] --> C
  A --> G
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. You need Hugo and Rust to build; the licence needs checking.

## What it is not
It is not the Freenet software itself, only the site and Ghost Keys.

## Alternatives
None named in the README.

## For you
Skip, because it is a project website unrelated to data or AI.
