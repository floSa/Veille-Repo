# DioxusLabs/dioxus

> **Rust framework** for web, desktop and mobile apps from a single codebase.

## The problem
Covering several platforms in Rust means assembling rendering, state and packaging.

## What it actually does
Declarative UI with the `rsx!` macro and signal-based state.
Web, webview, server and liveview renderers, plus an experimental WGPU renderer.
Server functions built on axum.
The `dx` CLI serves, hot-reloads and packages.

## How it is wired
```mermaid
flowchart TD
  RSX["packages/rsx"] --> C["packages/core"]
  S["signals"] --> C
  C --> W["packages/web"]
  C --> D["packages/desktop"]
  C --> SSR["packages/ssr"]
  CLI["packages/cli"] --> W
```

## Trying it
```bash
curl -fsSL https://dioxuslabs.com/install.sh | bash
cargo run --example <example>
dx serve --example <example> --platform web -- --no-default-features
```

## Cost and gotchas
Rust required. The main branch targets the git version; examples for the stable version are on the 0.6 branch.

## What it is not
Not a data dashboard tool. Hot-reloading of Rust code and native rendering are experimental.

## Alternatives
None named in the README.

## For you
Skip: a front-end bet in Rust, with no payoff for pipelines and models.
