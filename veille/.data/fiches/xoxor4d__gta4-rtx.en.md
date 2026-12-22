# xoxor4d/gta4-rtx

> An **RTX Remix compatibility mod** for GTA IV, intended for players with a recent graphics card.

## The problem
This old game does not work as is with RTX Remix path tracing.

## What it actually does
It intercepts the game's rendering and sends meshes and lights to Remix.
It adds DLSS, HDR, volumetric sky, an F4 menu and an installer.
It bundles a Remix runtime and a fork of FusionFix.

## How it is wired
```mermaid
flowchart TD
  GB["generate-buildfiles_vs22.bat"] --> PM["premake5.lua"]
  PM --> GT["src/gta4"]
  PM --> SI["src_installer"]
  GT --> SH["src/shared"]
  GT --> DP["deps"]
  SI --> AI["assets_installer"]
```

## Trying it
```bash
git clone --recurse-submodules https://github.com/xoxor4d/gta4-rtx.git
```

## Cost and gotchas
Requires the game at version 1.2.0.59 and a powerful NVIDIA card. The processor can limit performance.
No license declared.

## What it is not
It is not a remaster.
Not everything works perfectly, the author says so.

## Alternatives
None named as a replacement.

## For you
Skip, since it is a game graphics mod contributing nothing to data work.
