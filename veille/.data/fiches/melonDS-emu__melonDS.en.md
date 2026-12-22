# melonDS-emu/melonDS

> A **Nintendo DS emulator**, with a DSi mode, for those who want to replay games on a computer.

## The problem
DS games require the original console. An accurate, fast emulator lets you run them on a modern machine.

## What it actually does
Emulates the console's ARM core and GPU in `src`, with a DSP (`src/teakra`) and a JIT code emitter (`src/dolphin`).
An interface in `src/frontend` handles display, and `src/net` adds local networking.
A free replacement BIOS (`freebios`) is provided.
DSi mode and OpenGL rendering are announced as needing improvement.

## How it is wired
```mermaid
flowchart TD
  FRONT["src/frontend"] --> CORE["src coeur ARM et GPU"]
  FRONT --> NET["src/net LAN"]
  CORE --> TEAK["src/teakra DSP"]
  CORE --> JIT["src/dolphin JIT"]
  CORE --> GL["src/OpenGL_shaders"]
  FREE["freebios"] --> CORE
```

## Trying it
No command documented in the README: building is described in BUILD.md.

## Cost and gotchas
Booting the firmware requires a BIOS and firmware dump from an original DS or DS Lite. DSi or 3DS firmware dumps do not boot; they are only used for directly launching games.

## What it is not
It is not a provider of games or firmware. Netplay is still on the to-do list.

## Alternatives
No alternative named in the README.

## For you
Skip it: a retro gaming project unrelated to data or AI, apart from curiosity about writing an emulator and a just-in-time compiler.
