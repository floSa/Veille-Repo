# blackboardsh/electrobun

> **Framework for creating and distributing desktop applications in TypeScript.**

## The problem
Electron applications produce large packages and updates.

## What it actually does
Main process on Bun, system webview or optional embedded Chromium, native Zig, C++ and Objective-C layer, typed RPC, updates via binary patches. The Hutch CLI manages the tools.

## How it is wired
```mermaid
flowchart TD
  H["hutch.config.ts"] --> B["package/build.ts"]
  B --> S["package/src"]
  S --> N["libNativeWrapper"]
  T["templates"] --> S
  K["kitchen/src"] --> S
```

## Trying it
```bash
bunx electrobun init
# ou
npx electrobun init
```

## Cost and gotchas
Free. On Linux, end users must have GTK 3 and WebKitGTK 4.1. The Hutch installer is a remote script executed directly.

## What it is not
Not compatible with Electron code as is. Cottontail is experimental; rendering varies with the system webview.

## Alternatives
None named as a competitor in the README.

## For you
Worth following for packaging a local AI tool in TypeScript; a still young ecosystem.
