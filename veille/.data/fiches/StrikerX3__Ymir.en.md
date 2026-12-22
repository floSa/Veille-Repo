# StrikerX3/Ymir

> Sega Saturn emulator under development, for players and retro enthusiasts.

## The problem
The Saturn is a complex console to emulate, and the original hardware is aging.

## What it actually does
It loads CHD, BIN+CUE, ISO and other disc images, detects the BIOS ROM and region, handles two controllers, save states and rewind. A debugger is in progress. The emulation logic lives in a separate library, used by the SDL3 frontend, a disassembler and a sandbox.

## How it is wired
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> CORE["libs/ymir-core"]
  VC["vcpkg.json"] --> CM
  CORE --> SDL["apps/ymir-sdl3"]
  CORE --> DASM["apps/ymdasm"]
  CORE --> SBX["apps/ymir-sandbox"]
  TST["tests/ymir-core-tests"] --> CORE
```

## Trying it
```bash
ymir-sdl3 --help
ymir-sdl3 > out.txt
```

## Cost and gotchas
Free, GPL-3.0. You must supply the BIOS ROM yourself. On Windows, the Visual C++ redistributable is required.

## What it is not
It is not a finished emulator, nor shipped with games or ROMs. Direct loading of .elf files is not supported.

## Alternatives
None named in the README.

## For you
Skip it: a hobby unrelated to data or ML.
