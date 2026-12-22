# snesrev/zelda3

> **Rewrite in C** of Zelda A Link to the Past, for players and the reverse-engineering curious.

## The problem
The original game only exists as SNES machine code, hard to read, modify or port.

## What it actually does
Reimplements the whole game in 70 to 80 kLOC of C, playable from start to finish. Adds widescreen, shaders, replayable saves and bug fixes. Can run the original code in parallel and compare RAM on every frame.

## How it is wired
```mermaid
flowchart TD
  M["src/main.c"] --> P["src/player.c"]
  M --> D["src/dungeon.c"]
  M --> O["src/overworld.c"]
  M --> S["snes/snes.c"]
  S --> V["snes/ppu.c"]
  S --> A["snes/dsp.c"]
  C["src/config.c"] --> M
```

## Trying it
The README documents Windows scripts (`extract_assets.bat`, `run_with_tcc.bat`); the only usage command:
```bash
./zelda3
```

## Cost and gotchas
A USA ROM of the game must be supplied to extract the assets. Building it yourself is mandatory, with Python, TCC and SDL2 on Windows.

## What it is not
Not a ready-to-download game, nor royalty-free as regards its assets. The licence is not identified by GitHub.

## Alternatives
No alternative named in the README.

## For you
Skip for work: only the frame-by-frame state comparison is an idea that carries over to validating a rewrite.
