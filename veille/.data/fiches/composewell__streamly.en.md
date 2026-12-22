# composewell/streamly

> **Haskell library** for data streams, for developers in that language.

## The problem
Not detailed: the supplied README is reduced to a pointer to `docs/User/Project/README.md`.

## What it actually does
Going by the code: basic stream types in `core/src/`, public API in `src/Streamly/`, GHCJS support, tests and benchmarks.

## How it is wired
```mermaid
flowchart TD
  CP["cabal.project"] --> CAB["streamly.cabal"]
  CAB --> SRC["src/Streamly/"]
  SRC --> CORE["core/src/"]
  CORE --> JS["jsbits/"]
  TEST["test/Streamly/"] --> SRC
  BENCH["benchmark/Streamly/"] --> SRC
```

## Trying it
No command documented.

## Cost and gotchas
Requires the Haskell ecosystem. The licence is not identified by GitHub and must be read before reuse.

## What it is not
Not a distributed stream engine or a tool for Python. Its performance is not documented in the material supplied.

## Alternatives
None cited in the README.

## For you
Skip unless you write pipelines in Haskell, which is rare in data and MLOps.
