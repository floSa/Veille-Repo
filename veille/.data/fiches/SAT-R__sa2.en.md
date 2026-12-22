# SAT-R/sa2

> **Ongoing decompilation** of the Sonic Advance games, for GBA reverse-engineering enthusiasts.

## The problem
Without source code, modding or porting these games means manipulating binary.
The engine's behaviour remains opaque.

## What it actually does
The repo rebuilds identical ROMs from C code, data, graphics and extracted MIDI.
About 60 SA2 functions do not match yet and more than 600 remain unnamed.
SDL, PS2 and PSP ports are possible, with widescreen display.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> SRC["src/game"]
  SRC --> PLT["src/platform"]
  SRC --> ASM["asm/non_matching"]
  MK --> GBA["tools/gbagfx"]
  GBA --> GFX["graphics"]
  M2A["tools/mid2agb"] --> SND["sound/sa2"]
```

## Trying it
```bash
make sdl
make sdl_win32
make ps2
```

## Cost and gotchas
GBA toolchain to install following the repo's instructions; PS2DEV or PSPDEV for those targets.
No licence, and the original game belongs to its publishers. LLM-generated contributions are refused.

## What it is not
It is neither a finished project nor a rights-free game.
The Win32 OpenGL port does not work.

## Alternatives
No alternative named in the README.

## For you
Skip: a reverse-engineering hobby, legally fragile and unrelated to data.
