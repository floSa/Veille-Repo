# Fable2Recomp/Fable-Return-to-Albion

> Native remake of Fable II and III by static recompilation of the Xbox 360 code, running on Godot.

## The problem
Fable II and III do not exist natively on modern PC, Mac or Android.

## What it actually does
A launcher takes your ISO and your update, recompiles the PowerPC code to native with the ReXGlue SDK, then runs it with Godot rendering. Multiplayer through RexNet in Rust, a mod system, Windows, Linux, macOS Apple Silicon and Android.

## How it is wired
Mermaid based on the supplied diagram, simplified.

```mermaid
flowchart LR
    I["ISO et Title Update"] --> W["Assistant du lanceur"]
    W --> C["Recompilateur ReXGlue"]
    C --> Z["Zig Clang"]
    Z --> N["librefii_generated"]
    N <--> G["Godot 4.7.1 .NET"]
    R["RexNet"] <--> G
```

## Trying it
```bash
git clone --recursive https://github.com/Fable2Recomp/Fable-Return-to-Albion.git
cd Fable-Return-to-Albion
cmake --preset linux-amd64-debug-netplay
cmake --build --preset linux-amd64-debug-netplay
```

## Cost and gotchas
You must own a legitimate copy of the game. Long build (about 20 min on a recent phone). Build requirements: Clang 20, CMake, .NET, Rust. A license is present but not identified; the README claims MIT and GPL-2.0 for part of it.

## What it is not
Not an emulator, and no game asset is distributed. Legally sensitive area: proprietary game.

## Alternatives
No alternative named in the README.

## For you
Ignore: a video game unrelated to data, AI or MLOps.
