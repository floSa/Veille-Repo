# uxlfoundation/oneTBB

> C++ template library for parallelism, without managing threads by hand.

## The problem
Writing multicore code with raw threads is heavy, poorly portable and hard to compose.

## What it actually does
Lets you describe logical parallelism rather than threads, with generic functions, interfaces and classes for data-parallel programming. It remains compatible with other threading libraries. The project is governed by the UXL Foundation and implements the oneAPI specification.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart TD
  A["Code C++ de l'application"] --> B["Gabarits oneTBB"]
  B --> C["Ordonnanceur de tâches"]
  C --> D["Threads du système"]
  D --> E["Cœurs du processeur"]
```

## Trying it
```bash
# Aucune commande dans le README : voir « Installation from Sources »
# et le README du système de build CMake.
```

## Cost and gotchas
Free. Needs a C++ compiler and CMake (or Bazel, basic support). The README defers the installation procedure to external documentation.

## What it is not
Not a distributed or GPU compute library: it targets the multicore of a single machine. It is not the historical TBB library: it was renamed oneTBB, with a migration guide.

## Alternatives
No alternative named in the README.

## For you
Watch: often an indirect dependency of compute libraries; worth knowing about, rarely to be used directly.
