# NotProtonNot/NotProton

> **macOS tool** that enables Steam Play in Steam to run Windows games through CrossOver.

## The problem
The macOS Steam client does not offer the compatibility layer available on Linux.

## What it actually does
Forces activation of Steam Play, present but inert, and ports Proton components.
Injects a library into Steam and modifies a copy of CrossOver.
Manages FEX and Rosetta versions, selectable per game.

## How it is wired
```mermaid
flowchart TD
  APP["app/Sources Swift"] --> DY["dylib/hooks"]
  DY --> RES["dylib/resolver"]
  RES --> SIG["signatures/macos.arm64"]
  APP --> BR["setup-wine-tree.sh"]
  BR --> NP["ntdll-patch"]
  NP --> LS["lsteamclient"]
  SS["steam-shim"] --> LS
```

## Trying it
```bash
brew install --cask notprotonnot/notproton/notproton
```

## Cost and gotchas
CrossOver (26.3 or the listed previews) is required, and it is paid. Do not use with Tuxera NTFS, risk of corruption.

## What it is not
It is not compatible with Valve Anti-Cheat: no matchmaking.
No alternative to CrossOver will be supported. The project is very recent.

## Alternatives
- Kaon: similar goal, cited in the README.
- mont127/Neutron: close idea, different implementation.

## For you
Skip, since this is gaming on Mac, with no data or AI use at all.
