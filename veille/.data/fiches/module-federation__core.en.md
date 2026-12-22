# module-federation/core

> **JavaScript tooling** for sharing modules between web applications, for micro-frontend architectures.

## The problem
Splitting a large web application forces you to duplicate code or redeploy everything together.

## What it actually does
Exports, loads at runtime and shares dependencies between applications.
Adds to the webpack 5 mechanism a runtime, plugins, a manifest, dynamic types and a Chrome extension.

## How it is wired
```mermaid
flowchart TD
  T["nx et turbo.json"] --> EN["packages/enhanced"]
  EN --> RC["packages/runtime-core"]
  BR["packages/bridge"] --> RC
  DTS["packages/dts-plugin"] --> EN
  MT["packages/metro-core"] --> RC
  DEMO["apps/runtime-demo"] --> RC
```

## Trying it
No command in the README, which points to the site's Quick Start.

## Cost and gotchas
Free under MIT. Adds complexity to the build and to shared version management.

## What it is not
It is not a UI framework nor a gain for a small application.

## Alternatives
None named in the README apart from the federation built into webpack 5, less extensive.

## For you
Ignore, because micro-frontends concern large web teams, not a data or MLOps profile.
