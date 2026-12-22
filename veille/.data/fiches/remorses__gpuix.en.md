# remorses/gpuix

> **React or Solid interfaces rendered by GPUI, Zed's GPU engine, without a web view.**

## The problem
Electron ships an entire browser for a desktop interface.
Fast native engines require leaving TypeScript.

## What it actually does
React and Solid reconcilers send batches of mutations to a Rust addon.
The addon keeps an element tree painted via Metal, DirectX, Vulkan or WebGPU in the browser.
Standalone binary with Bun, updates from GitHub releases, hot reload.

## How it is wired
```mermaid
flowchart TD
  ex["example-app/app.tsx"] --> rc["react/reconciler/host-config.ts"]
  sd["solid/src/renderer.ts"] --> hr["host-runtime.ts"]
  rc --> hr
  hr --> lib["native/src/lib.rs"]
  lib --> et["element_tree.rs"]
  et --> rend["renderer.rs : GPUI"]
```

## Trying it
```bash
bunx @gpuix/cli new my-app
cd my-app
bun run dev
```

## Cost and gotchas
Free; pre-1.0 version, pin the adapter and `@gpuix/native` to the exact same version.
Text without `color` shows in black; no update rollback on Windows.

## What it is not
It is not the DOM: CSS and web libraries do not apply as is.
It is not stable: breaking changes are announced before v1.

## Alternatives
No alternative named in the README.

## For you
Worth watching: handy for a desktop app around an agent (native Markdown, diff, code), but too young for a deliverable.
