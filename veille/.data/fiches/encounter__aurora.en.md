# encounter/aurora

> GameCube and Wii compatibility layer for porting decompiled games to modern platforms.

## The problem
Decompiled code calls Dolphin APIs that do not exist on PC and mobile. Graphics, controllers, discs and saves have to be rewritten.

## What it actually does
Reimplements GX, PAD, DVD and CARD on top of SDL3 and WebGPU (Dawn), for D3D12, Vulkan and Metal.
Handles pipeline cache, textures in Dolphin format, widescreen and `.gci` and `.raw` saves.
Powers finished ports, including Dusklight.

## How it is wired
```mermaid
flowchart TD
  DH["include/dolphin/gx.h"] --> GX["lib/dolphin/gx/GXManage.cpp"]
  GX --> GXC["lib/gx/command_processor.cpp"]
  GXC --> PC["lib/gfx/pipeline_cache.cpp"]
  PC --> RW["lib/gfx/render_worker.cpp"]
  RW --> WG["lib/webgpu/gpu.cpp"]
  DH --> PAD["lib/dolphin/pad/pad.cpp"]
  DH --> DVD["lib/dolphin/dvd/dvd.cpp"]
```

## Trying it
No command in the README: compilation is described in `docs/building.md` (CMake).

## Cost and gotchas
C++ toolchain and CMake, plus the original game data, which you must supply yourself for a port.

## What it is not
It is not an emulator: you need decompiled source code to recompile with the library.

## Alternatives
No alternative named in the README.

## For you
Skip: retro game porting work, with no use in data, AI or MLOps.
