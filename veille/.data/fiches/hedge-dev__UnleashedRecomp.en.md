# hedge-dev/UnleashedRecomp

> **Unofficial PC port** of Xbox 360 Sonic Unleashed through static recompilation.

## The problem
This game has no PC version, and emulation causes stuttering and limits the settings.

## What it actually does
XenonRecomp and XenosRecomp convert PowerPC code and shaders into C++ and HLSL.
A new rendering engine brings high resolution, ultrawide, high frame rates and mods.
A built-in installer asks for the files from your copy of the game.

## How it is wired
```mermaid
flowchart TD
  xenon["tools/XenonRecomp"] --> patch["UnleashedRecomp/patches"]
  xenos["tools/XenosRecomp"] --> gpu["UnleashedRecomp/gpu"]
  inst["UnleashedRecomp/install"] --> app["app.cpp"]
  app --> gpu
  app --> ui["UnleashedRecomp/ui"]
```

## Trying it
No documented command: download the release, extract it and run the executable.

## Cost and gotchas
You must own the Xbox 360 game (US or EU), the update, and the hardware to extract it. AVX CPU, D3D12 or Vulkan 1.2 GPU, 8 GB of RAM.

## What it is not
No game data is provided.
Stuttering and bugs at high frame rates remain.

## Alternatives
None named in the README.

## For you
Ignore: a gaming reverse-engineering feat, with no data or AI application.
