# mattias800/prosper

> **PS5-to-PC compatibility layer, and an experiment in development driven by AI agents.**

## The problem
Game preservation requires lengthy reverse engineering, with few people to do it.
The author is testing whether AI agents can carry it out.

## What it actually does
The x86-64 code runs natively: loading of SELF modules, reimplemented system libraries and GPU translation to Vulkan.
The agents follow a charter, numerical and image tests, and refuted hypotheses are recorded.
The human steers and reviews without writing code.

## How it is wired
```mermaid
flowchart TD
  SELF["src/self/"] --> LOAD["src/loader/"]
  LOAD --> HOST["src/host/"]
  LOAD --> HLE["src/hle/"]
  HLE --> GPU["src/gpu/"]
  FRONT["frontends/"] --> HLE
  TEST["tests/"] --> GPU
```

## Trying it
```bash
cmake -S prosper -B prosper/build-linux -G Ninja
cmake --build prosper/build-linux
ctest --test-dir prosper/build-linux --no-tests=error
```

## Cost and gotchas
You need Vulkan 1.4, a C++20 compiler and an already decrypted dump obtained legally. With no declared license, reuse is not authorised by default.

## What it is not
Not a product: no support and no promise that a title works outside the documented path.
It decrypts nothing and holds no key.

## Alternatives
None cited; the README compares the approach to Wine.

## For you
Keep an eye on it for the method: `CLAUDE.md` and the evidence rules are a concrete case of agents on a long project.
