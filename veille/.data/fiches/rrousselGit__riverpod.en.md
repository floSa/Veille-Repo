# rrousselGit/riverpod

> **A reactive caching** and data-binding library for Dart and Flutter applications.

## The problem
Managing loading, errors and refreshes by hand in an interface produces repetitive and fragile code.
The logic ends up mixed with the display.

## What it actually does
You write a function annotated `@riverpod`; its result is cached and exposed as an `AsyncValue`.
`ProviderContainer` stores, resolves and disposes of providers; the interface observes them via `ref.watch`.
The repository also provides a code generator, lint rules, a debug tool and SQLite persistence.

## How it is wired
```mermaid
flowchart TD
  anno["riverpod_annotation"] --> gen["riverpod_generator"]
  gen --> core["packages/riverpod"]
  flut["flutter_riverpod"] --> core
  hooks["hooks_riverpod"] --> core
  lint["riverpod_lint"] --> gen
  dev["riverpod_devtool"] --> core
  sql["riverpod_sqflite"] --> core
```

## Trying it
No installation command in the README; it points to the documentation on riverpod.dev.

## Cost and gotchas
Free. Requires the Dart or Flutter SDK, and code generation adds a build step. Persistence is announced as experimental.

## What it is not
It is not an application framework nor a network client.
It is only of interest in Dart.

## Alternatives
- Provider: the README presents Riverpod as its anagram and successor, for those staying on the existing one.

## For you
Skip it: useful for Flutter mobile development, unrelated to data, AI or MLOps work.
