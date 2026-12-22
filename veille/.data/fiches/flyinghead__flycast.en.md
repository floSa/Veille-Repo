# flyinghead/flycast

> **Cross-platform emulator** for Dreamcast, Naomi and Atomiswave, derived from reicast, for gamers.

## The problem
These Sega consoles and arcade cabinets are no longer sold.
Their games need an emulator to run on current hardware.

## What it actually does
The `core/` folder emulates the hardware, the rendering (Vulkan, OpenGL) and the network.
Each folder in `shell/` adapts it to a platform: Android, libretro, Linux, Apple, Switch.
Builds are published, and iOS support has been dropped.

## How it is wired
```mermaid
flowchart TD
  M["CMakeLists.txt"] --> H["core/hw"]
  H --> R["core/rend"]
  H --> N["core/network"]
  A["shell/android-studio"] --> H
  L["shell/libretro"] --> H
```

## Trying it
```bash
git clone --recursive https://github.com/flyinghead/flycast.git
cd flycast
mkdir build && cd build
cmake ..
make
```

## Cost and gotchas
Building requires SDL2, libcurl, libudev and CMake.
GPL-2.0 licence; games are not provided.

## What it is not
It is not a source of games or BIOS.
No iOS version is maintained.

## Alternatives
None named in the README apart from reicast, from which it derives.

## For you
Ignore it for work: retro leisure, unrelated to data or AI.
