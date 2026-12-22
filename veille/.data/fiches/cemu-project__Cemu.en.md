# cemu-project/Cemu

> **Wii U emulator in C++**, to play games and homebrew on Windows, Linux and macOS.

## The problem
Wii U games remain tied to a console that is no longer produced.

## What it actually does
The emulation core is in `src/Cafe`, the interface in `src/gui`, the controllers in `src/input`.
Per-game profiles are loaded from `bin/gameProfiles`.
Runs most games in a playable state.

## How it is wired
```mermaid
flowchart TD
  M["src/main.cpp"] --> GUI["src/gui"]
  M --> CAFE["src/Cafe"]
  GUI --> IN["src/input"]
  CAFE --> GP["bin/gameProfiles"]
  CAFE --> H264["ih264d"]
```

## Trying it
No command documented in the README: releases or Flathub; building is described in BUILD.md.

## Cost and gotchas
64-bit machine. The macOS version is experimental, with degraded performance on ARM.

## What it is not
No games are provided.
It is not a perfect emulator: check the compatibility list.

## Alternatives
No alternative named in the README.

## For you
Skip: leisure, nothing for data or AI.
