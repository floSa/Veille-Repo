# zed-industries/gpui

> GPU-accelerated Rust GUI framework, spun out of the Zed editor, for native application developers.

## The problem
Building a fast, cross-platform native interface in Rust without going through an embedded browser.

## What it actually does
Draws directly via Metal, DirectX 11, wgpu or WebAssembly, at a claimed 120 frames per second. Layout follows flexbox, with styling written as Tailwind-like method calls. Views are rebuilt from Rust state, with no virtual DOM: you call `cx.notify()`.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Application Rust"] --> B["gpui (vues, éléments)"]
  B --> C["gpui_platform"]
  C --> D["Metal / DirectX 11 / wgpu"]
  C --> E["WebAssembly"]
```

## Trying it
```bash
cargo new my-app
cd my-app
cargo add gpui gpui_platform --features gpui_platform/font-kit,gpui_platform/wayland,gpui_platform/x11
cargo run
```

## Cost and gotchas
Free. Requires an up-to-date stable Rust (no guaranteed MSRV) and system dependencies. Pre-1.0 versions may break the API. The multithreaded web build requires Rust nightly. License present but not identified by GitHub.

## What it is not
Not stable: pre-1.0, it evolves with Zed. Not a data visualization tool.

## Alternatives
No alternative named in the README.

## For you
Ignore: an unstable Rust UI framework brings nothing to data, AI or MLOps work.
