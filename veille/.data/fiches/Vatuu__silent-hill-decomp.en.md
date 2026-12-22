# Vatuu/silent-hill-decomp

> Work-in-progress **decompilation** of the C code of Silent Hill on PlayStation, for reverse engineering enthusiasts.

## The problem
The game's source code is not available, which limits understanding and mods.

## What it actually does
Reconstructs C that recompiles identically to the original binary.
Splits the ROM per version, compiles with the period tools and verifies with objdiff.
The work is done by humans; naming and documentation remain to be done.

## How it is wired
```mermaid
flowchart TD
  ROM["rom/image"] --> CFG["configs"]
  CFG --> NJ["ninja_config.py"]
  NJ --> TOOLS["tools gcc 2.8.1 objdiff"]
  TOOLS --> BODY["src/bodyprog"]
  TOOLS --> MAPS["src/maps"]
```

## Trying it
No command documented in the provided README.

## Cost and gotchas
You need a legally obtained image of the game. The licence is not recognised: check it before reuse.

## What it is not
Not a PC port and it will not produce one.
The code is not ready to be ported: documentation and structure are still changing.

## Alternatives
Not documented.

## For you
Skip: a reverse engineering curiosity with no link to data or AI.
