# acterglobal/a3

> **Collaborative application** on Matrix, messaging with task lists and structured discussions.

## The problem
Group messengers lose tasks and discussions in the thread.

## What it actually does
Cross-platform Flutter interface on top of a Rust core using Matrix.
The Cargo workspace compiles `native/acter` on `native/matrix`, exposed to Dart by `packages/rust_sdk`.
This role is inferred from the file tree, the README being very short.

## How it is wired
```mermaid
flowchart TD
  CARGO["Cargo.toml"] --> ACT["native/acter"]
  ACT --> MTX["native/matrix"]
  RSDK["packages/rust_sdk"] --> ACT
  LIB["app/lib"] --> RSDK
  CLI["native/cli"] --> ACT
  MAIN["main.dart"] --> LIB
```

## Trying it
No command documented; nightly versions are published in the releases.

## Cost and gotchas
Compiling requires Flutter and Rust. A Matrix server is needed. Licence to be checked.

## What it is not
It is not a Matrix server.
The available documentation is too thin to judge maturity.

## Alternatives
No alternative named apart from the comparison to WhatsApp.

## For you
Skip: a social application, and the README does not allow it to be assessed.
