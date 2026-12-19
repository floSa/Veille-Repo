# Filoppi/Luma-Framework

> Graphics mod framework for DirectX 11 games, for Windows game modders.

## The problem
Improving a game's rendering (HDR output, DLSS) requires replacing passes and shaders without the game's source code.

## What it actually does
Relies on the ReShade add-on to add or replace render passes through DirectX hooks. `Source/Core` provides the base, each game has its module in `Source/Games` and its HLSL shaders in `Shaders`. A graphics analyzer captures DX draws and dispatches.

## How it is wired
```mermaid
flowchart TD
  A["Source/External"] --> B["Source/Core"]
  B --> C["Source/Games"]
  C --> D["Shaders/Prey"]
  C --> E["Shaders/INSIDE"]
  F["Source/Graphics Analyzer"] --> B
  G["Scripts/package.ps1"] --> C
```

## Trying it
No command: open `Luma.sln` in Visual Studio and build, after setting `LUMA_<GAME>_BIN_PATH`.

## Cost and gotchas
Windows 11, SDK 10.0.26100.0, Visual Studio 2026 (C++ component), VC++ redist, ReShade 6.6.0+. Prey additionally requires vcpkg. Debugging often fails on DRM-protected games.

## What it is not
Not a ready-to-play mod: it is a development framework. It is separate from the Starfield and Kingdom Come Deliverance mods, which do not rely on it. DirectX 11 only.

## Alternatives
RenoDX (cited by the README, which it draws inspiration from; Luma goes further in replacing rendering techniques).

## For you
Ignore: game graphics modding, unrelated to your profile, and the license must be verified before any reuse.
