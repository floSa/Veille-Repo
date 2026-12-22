# libretro/RetroArch

> **Reference frontend** for the libretro API: runs emulators and game engines.

## The problem
Each emulator handles video, audio, gamepads and platforms in its own way.

## What it actually does
Loads libretro "cores" as dynamic libraries and manages input, audio, video and lifecycle.
Adds shaders, rewind, recording and latency reduction.
Ported to a very wide list of platforms.

## How it is wired
```mermaid
flowchart TD
  CMD["command.c"] --> CFG["configuration.c"]
  CMD --> CNT["content.h"]
  CNT --> RT["core runtime"]
  CFG --> OPT["core options"]
  OPT --> RT
  RT --> AUD["audio_driver.c"]
  RT --> VID["gfx/"]
```

## Trying it
No documented command; the binaries are on the buildbot.

## Cost and gotchas
Free, GPL-3.0. You must supply a libretro core and content. Close to 3,000 open issues.

## What it is not
Not an emulator on its own.
No game is provided.

## Alternatives
None named as an alternative in the README.

## For you
Skip it: an emulation hobby, with no link to data.
