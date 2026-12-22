# skypjack/entt

> **Header-only C++ library, entity-component system and utilities for games.**

## The problem
Managing many objects with varied behaviours through inheritance becomes rigid and slow.

## What it actually does
A registry creates entities, attaches components to them and queries them through views. On top of that come runtime reflection, an execution graph, signals, resource management and containers.

## How it is wired
```mermaid
flowchart TD
  APP["Application C++"] --> REG["registry.hpp"]
  APP --> VIEW["view.hpp"]
  REG --> STO["storage.hpp"]
  STO --> SP["sparse_set.hpp"]
  APP --> META["meta.hpp"]
  APP --> FLOW["flow.hpp"]
```

## Trying it
```bash
brew install skypjack/entt/entt
```

## Cost and gotchas
Free. Requires a C++20 compiler; the tests need CMake 3.28 and GoogleTest.

## What it is not
Not a game engine: no rendering or physics. The advertised performance should be measured with the benchmark option.

## Alternatives
None named with a repo in the README.

## For you
Relevant for a C++ simulation with many agents; irrelevant to ML work in Python.
