# florinp93/hells-gate-recomp

> **PC port of Dante's Inferno** by static recompilation, for people who own the Xbox 360 game.

## The problem
The game does not exist on PC, and emulation is costly.

## What it actually does
The PowerPC executable is translated into C++ with the ReXGlue SDK, then compiled.
A Vulkan renderer replaces Direct3D: any resolution, ultrawide, up to 240 frames per second.
An installer extracts your ISO.

## How it is wired
```mermaid
flowchart TD
  SE["setup.sh"] --> PA["patches"]
  PA --> CM["CMakeLists.txt"]
  CM --> M["main.cpp"]
  M --> D3["d3d_hooks.cpp"]
  D3 --> R["renderer.cpp"]
  R --> V["vulkan_device.cpp"]
  LL["launcher-linux/main.cpp"] --> M
```

## Trying it
```bash
git clone --depth 1 --recurse-submodules https://github.com/DiligentGraphics/DiligentCore.git thirdparty/diligent-core
./setup.sh
```

## Cost and gotchas
You need your own ISO and a Vulkan driver. On Linux x86-64, compilation or Proton.
No licence declared.

## What it is not
It is not an official product and no game file is provided.
The openSUSE build is not tested end to end.

## Alternatives
None named as a replacement.

## For you
Ignore it, since it is a game port unrelated to data.
