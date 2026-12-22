# xmake-io/xmake

> A **Lua-based build tool** with an integrated package manager, mainly for C and C++.

## The problem
Configuring a cross-platform C/C++ project and its dependencies with CMake takes a lot of ceremony.

## What it actually does
An `xmake.lua` file declares targets and dependencies; packages are downloaded and compiled.
Also compiles CUDA, Zig, Windows drivers and Darwin applications.
Local or remote build cache, distributed compilation and IDE project generation.
A small C core embeds Lua and loads modules, rules and templates.

## How it is wired
```mermaid
flowchart TD
  SRC["core/src"] --> MAIN["xmake/core main.lua"]
  MAIN --> MOD["xmake/modules"]
  MOD --> RUL["xmake/rules"]
  MOD --> TPL["xmake/templates"]
  TEST["tests/run.lua"] --> MOD
```

## Trying it
```bash
curl -fsSL https://xmake.io/shget.text | bash
xmake
xmake run console
xmake project -k compile_commands
```

## Cost and gotchas
Free; you need a compiler. Installation goes through a remote script run directly: read it first.
Packages are fetched from the network at build time.

## What it is not
Not the ecosystem standard: third-party projects mostly ship CMake.
The speed comparisons come from the project itself.

## Alternatives
No alternative detailed; Ninja and CMake, cited in the benchmark, are the references.

## For you
Keep an eye on it if you write your own C++ or CUDA extensions, where built-in dependencies save time.
