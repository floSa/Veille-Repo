# zeldaret/oot

> **Decompilation of Ocarina of Time** in C, for study and modding, without the game assets.

## The problem
The game only exists as a binary ROM: impossible to understand or modify it cleanly without source code.

## What it actually does
Reconstructs source code that recompiles ROMs identical to the originals for many versions (NTSC, PAL, GameCube, iQue), with MD5 verification. Assets are extracted from your own ROM.

## How it is wired
```mermaid
flowchart TD
  base["baseroms/"] --> make["Makefile"]
  tools["tools/ compilateurs"] --> make
  inc["include/"] --> code["src/code"]
  code --> spec["spec/"]
  over["src/overlays"] --> spec
  spec --> ld["linker_scripts/makerom.ld"]
  make --> ld
```

## Trying it
```bash
git clone https://github.com/zeldaret/oot.git
cd oot
make setup VERSION=ntsc-1.0
make VERSION=ntsc-1.0
```

## Cost and gotchas
You need to own a copy of the game, Python 3.10+, MIPS binutils and Linux or WSL. No declared license.

## What it is not
Not a PC port. Work in progress: the code may change heavily and some parts are not yet shiftable.

## Alternatives
None named in the README.

## For you
Skip it: a reverse engineering curiosity, not reusable in data and legally unclear for lack of a license.
