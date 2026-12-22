# InoriRus/Kyty

> A PS4 and PS5 emulator at an early stage, for those curious about emulation on Windows.

## The problem
Running a PS4 or PS5 game or program without the console requires an emulator.
The platform is complex and poorly covered.

## What it actually does
It runs a few simple PS4 games and PS5 homebrew.
The author reports graphical glitches, crashes, freezes and low frame rates.
Audio, MP4 video, networking and multi-user are missing.
The save folder and system settings are hard-coded.

## How it is wired
```mermaid
flowchart TD
  bld["_Build"] --> cm["source/CMakeLists.txt"]
  cm --> launcher["source/launcher"]
  launcher --> emu["source/emulator"]
  emu --> lib["source/lib"]
  lib --> tp["source/3rdparty"]
  lib --> inc["source/include"]
```

## Trying it
No documented commands: the README only lists the toolchains and required versions.

## Cost and gotchas
Free; Windows 10 x64, Vulkan SDK 1.2.198.1 and Qt 5.15.0 required, with the Qt5_DIR variable.
The MSVC compiler is not supported.

## What it is not
Not an emulator capable of running the commercial catalog.
Not a recently active project: last push in May 2024.

## Alternatives
None named in the README.

## For you
Skip it: a C++ graphics reverse engineering project, unrelated to data or MLOps and without recent activity.
