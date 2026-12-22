# willfaust/Madeira

> **Runs Windows PC games on iPhone without jailbreak, for the curious and for players.**

## The problem
iOS does not run x86 Windows software.

## What it actually does
FEX-Emu translates x86 code to ARM64, Wine provides Windows, DXMT and a home-grown D3D12 draw with Metal.
Everything runs in a single process, the Wine server included.
Game library, Steam and cloud saves, controllers and keyboard.

## How it is wired
```mermaid
flowchart TD
  APP["MadeiraApp.swift"] --> BR["FEXBridge.mm"]
  BR --> JIT["JITAllocator.c"]
  BR --> WINE["Wine ARM64EC"]
  WINE --> FEX["FEX"]
  WINE --> SRV["main_ios.c"]
  WINE --> DXMT["DXMT vers Metal"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/willfaust/Madeira.git
```

## Cost and gotchas
iOS 26 minimum, JIT via debugger and sideloading with an Apple ID (7-day signature on the free tier).
The Visual C++ runtime is not provided.

## What it is not
Not an App Store app nor guaranteed compatibility: performance varies widely from game to game.

## Alternatives
No alternative named in the README.

## For you
Worth following as a binary translation feat, with no use for data or AI.
