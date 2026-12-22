# dariulone/cyberpunk-vr-port

> **VR mod** for Cyberpunk 2077: true stereo, head tracking and controller-driven hands.

## The problem
Cyberpunk 2077 has no VR mode: no stereo, no hand aiming, no body following the headset.

## What it actually does
A RED4ext plugin drives OpenXR, renders a real second view and offers AFW to lighten the GPU load.
It adds a full body in VR, physical reloading on thirteen weapons, gesture melee, driving, frame generation and per-eye upscalers.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/Main.cpp"] --> HOOKS["src/Hooks"]
  HOOKS --> REND["src/Render"]
  REND --> SHAD["src/Shaders"]
  MAIN --> LUA["src/Lua"]
  LUA --> CET["mods/cet"]
  SCR["scripts/"] --> MAIN
```

## Trying it
```bash
cmake --build build --config Release --target cyberpunkvrport_stereo
pwsh scripts\deploy_stereo.ps1 -GameRoot "<game root>"
```

## Cost and gotchas
Free, but you need the game at version 2.5, RED4ext 1.31.0 at least, a VR headset and a good GPU. Another `dxgi.dll` proxy will conflict.

## What it is not
Not a product affiliated with CD Projekt Red; the README calls it experimental and advises making backups.
Engine offsets are tied to the game version: an update can break it.

## Alternatives
- R.E.A.L. VR: another solution cited, incompatible with this plugin at the same time.

## For you
Skip it: graphics injection work that is interesting to read, but of no use for a data or AI profile.
