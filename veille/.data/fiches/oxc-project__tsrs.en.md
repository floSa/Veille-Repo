# oxc-project/tsrs

> Rust replacement for the TypeScript 7 compiler and its language server, for TypeScript projects.

## The problem
TypeScript type checking consumes a lot of memory and time on large projects.

## What it actually does
Compiler and language server compatible with TypeScript 7, aiming for 100% conformance with TypeScript 7.1. A `--fast` mode adapts the number of checkers and enables caches. `tsrs-lint` can serve as a backend for Oxlint's typed rules. A `@tsrs/wasm` package targets WebAssembly.

## How it is wired
Simplified diagram based on the fiche, no diagram supplied.
```mermaid
flowchart LR
  P["Projet TypeScript"] --> T["tsrs : vérification et émission"]
  T --> F["--fast : caches, vérificateurs adaptatifs"]
  T --> L["tsrs-lint"]
  L --> O["Oxlint 1.92+"]
  T --> W["@tsrs/wasm"]
```

## Trying it
```bash
pnpm add -D tsrs
pnpm exec tsrs --noEmit --fast
pnpm add -D oxlint tsrs
TSRS_FAST=1 pnpm exec oxlint --type-aware --type-check
```

## Cost and gotchas
Free, Apache-2.0. Incomplete conformance: differences in diagnostics from TypeScript are documented. Versioning follows TypeScript's, with a counter specific to prereleases.

## What it is not
Not yet a stable release: the target is 7.1. Not a new language, it follows TypeScript.

## Alternatives
tsgolint is cited as the current backend for Oxlint's typed rules, which `tsrs-lint` can replace.

## For you
Watch: interesting if you maintain interfaces or tools in TypeScript, but still young and far from the data / AI core.
