# ninja-build/ninja

> **Small, fast build system, usually driven by a generator such as CMake.**

## The problem
Incremental builds of large projects waste time working out what to recompile.

## What it actually does
Reads `build.ninja`, builds the dependency graph, runs commands in parallel and logs the results. A single binary is enough, with no installation.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/ninja.cc"] --> MP["manifest_parser.cc"]
  LEX["lexer.cc"] --> MP
  MP --> ST["state.cc"]
  ST --> GR["graph.cc"]
  GR --> BD["build.cc"]
  BD --> SP["subprocess-posix.cc"]
  BD --> BL["build_log.cc"]
```

## Trying it
```bash
cmake -Bbuild-cmake -DBUILD_TESTING=OFF
cmake --build build-cmake
```

## Cost and gotchas
Free. Building goes through Python or CMake; Linux, Mac and Windows binaries exist.

## What it is not
Not a configuration generator or a package manager. Not a library: no public API.

## Alternatives
None named in the README.

## For you
Useful as soon as you compile C++ or CUDA extensions: it shortens rebuilds effortlessly.
