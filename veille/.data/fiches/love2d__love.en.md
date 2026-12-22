# love2d/love

> **Cross-platform 2D game framework in Lua, for independent developers.**

## The problem
Writing a portable 2D game requires handling graphics, sound and platforms by hand.
Full engines are heavy for a small project.

## What it actually does
Runs Lua projects with graphics, audio and other modules, on Windows, macOS, Linux, Android and iOS.
OpenGL, Vulkan or Metal rendering through SDL3.
Test suite covering the APIs, launched like an ordinary game.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> MAIN["src/love.cpp"]
  MAIN --> MOD["src/modules"]
  MOD --> COM["src/common"]
  MOD --> LIB["src/libraries"]
  MAIN --> SCR["src/scripts"]
  TEST["testing/main.lua"] --> MOD
```

## Trying it
```bash
cmake -B build -S. --install-prefix $PWD/prefix
cmake --build build --target install -j$(nproc)
love testing
```

## Cost and gotchas
The `main` branch prepares the next major version and is not stable.
Contributions produced with generative AI are refused.

## What it is not
Not an engine with a visual editor or 3D.
The documentation is on an external wiki.

## Alternatives
None cited in the README.

## For you
Skip it: game development in Lua, far from data and MLOps.
