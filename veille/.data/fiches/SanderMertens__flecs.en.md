# SanderMertens/flecs

> **Entity component system in C99 and C++17 for large-scale games and simulations.**

## The problem
Classic object hierarchies cope badly with millions of simulated entities.
The code becomes rigid and cache-unfriendly.

## What it actually does
Stores entities by archetype in columns, with queries, relationships between entities and hierarchies.
Multi-core scheduler, reflection with JSON serialisation, statistics and web interface.
No dependencies; also compiles for the browser.

## How it is wired
```mermaid
flowchart TD
  INC["include/flecs.h"] --> SRC["src"]
  SRC --> Q["src/query"]
  Q --> ST["src/storage"]
  ST --> DS["src/datastructures"]
  SRC --> AD["src/addons"]
  SRC --> DIST["distr/flecs.c"]
```

## Trying it
No installation command documented in the README, only C and C++ examples.

## Cost and gotchas
The C#, Rust, Zig or Lua bindings are maintained by the community and may lag behind.
Check the licence in the repo.

## What it is not
Not a game engine: neither rendering nor physics in the core.
No Python binding mentioned.

## Alternatives
None mentioned in the README.

## For you
Keep an eye on it if you write a multi-agent simulation in C++; without a Python binding, it fits poorly into a data flow.
