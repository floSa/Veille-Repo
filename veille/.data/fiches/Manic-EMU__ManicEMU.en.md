# Manic-EMU/ManicEMU

> **Multi-system retro emulator** for iOS, intended for players who have their own backups.

## The problem
Playing several consoles on an iPhone often requires one application per system.
Saves and controllers are handled differently.

## What it actually does
It brings together consoles, arcade, computers and mobile Java around Libretro and dedicated cores.
Saves, cheats, filters, iCloud synchronisation, cloud imports and RetroAchievements.
No game or BIOS is provided.

## How it is wired
```mermaid
flowchart TD
  X["ManicEmu.xcodeproj"] --> A["ManicEmu"]
  X --> TV["ManicEmuTV"]
  A --> C["Cores"]
  A --> S["System.core"]
  G["GenSystemCore.sh"] --> S
  V["VerifyLFS.sh"] --> S
```

## Trying it
```sh
brew install git-lfs
git lfs install
git clone --recursive https://github.com/Manic-EMU/ManicEMU.git
```

## Cost and gotchas
Apple Developer account and third-party API keys for some features at build time; Xcode 26.
Compatibility varies with device, iOS and JIT. In-app purchases mentioned.

## What it is not
It is not a source of ROMs.
The App Store and sideload builds may differ.

## Alternatives
No alternative named in the README.

## For you
Skip: gaming leisure, unrelated to data or AI.
