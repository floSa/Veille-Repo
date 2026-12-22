# Jetsku/KytyPS5

> **An experimental fork** of a PlayStation 5 translation layer for Windows and Linux.

## The problem
PS5 games do not run on PC.
Compatibility requires translating system calls and graphics.

## What it actually does
Written in C++, it loads a game, reimplements its system libraries and renders in Vulkan 1.3.
The branch integrates the U59 rendering engine and fixes for Demon's Souls.
A launcher and an update tool are provided; macOS is experimental.

## How it is wired
```mermaid
flowchart TD
  LA["src/launcher"] --> LD["src/loader"]
  LD --> LI["src/libs"]
  LI --> GF["src/graphics"]
  GF --> CM["src/common"]
  TP["3rdparty"] --> GF
  T["tests"] --> LI
```

## Trying it
```bash
git submodule update --init --recursive
cmake --build _Build/linux --target launcher --parallel
./_Build/linux/install/kyty_emulator --game "/games/ExampleGame"
```
The full CMake configuration precedes the build in the README.

## Cost and gotchas
Vulkan 1.3 GPU and x86-64 processor. Only legally obtained games are to be used.
Crashes and graphical glitches expected.

## What it is not
It is not affiliated with Sony, and no 60 FPS is claimed.
The badges and the general description refer to the upstream project.

## Alternatives
- Cosmo/KytyPS5: a fork for Xbox Series X.

## For you
Skip it: game emulation, unrelated to your work.
