# eden-emulator/mirror

> **Mirror of Eden**, a free Switch emulator in C++ derived from yuzu, for PC and Android.

## The problem
After yuzu disappeared, a maintained Switch emulator is needed.

## What it actually does
Emulates the system, recompiles the CPU with dynarmic and handles the GPU, with Qt and Android interfaces.
The README claims it runs most commercial games at full speed on sufficient hardware.

## How it is wired
```mermaid
flowchart TD
  yuzu["src/yuzu"] --> core["src/core"]
  andr["src/android"] --> core
  core --> dyn["src/dynarmic"]
  core --> vid["src/video_core"]
  cm["CMakeLists.txt"] --> core
  cpm["cpmfile.json"] --> ext["externals"]
```

## Trying it
No command in the README; see the build guide or the releases page.

## Cost and gotchas
Free; powerful enough hardware required. Games and system files must be supplied by you, in compliance with the law.

## What it is not
Not the main repository: it is a mirror.
No published compatibility list.

## Alternatives
- yuzu: the project Eden is derived from.

## For you
Skip it: game emulation, of no interest for data or AI.
