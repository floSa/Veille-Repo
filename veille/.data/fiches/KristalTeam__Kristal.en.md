# KristalTeam/Kristal

> **DELTARUNE fangame engine** in Lua with LÖVE, for creating worlds and battles.

## The problem
Recreating DELTARUNE's battle and exploration systems from scratch takes a lot of work.

## What it actually does
`main.lua` runs `src/kristal.lua`, which loads the engine and the data (items, spells, actors).
Mods start from `mod_template` or `mods/example` to override these elements.
Per-chapter configurations are provided.

## How it is wired
```mermaid
flowchart TD
  MA["main.lua"] --> KR["src/kristal.lua"]
  KR --> EN["src/engine"]
  EN --> UT["src/utils"]
  KR --> IT["data/items"]
  KR --> AC["data/actors"]
  MT["mod_template"] --> EX["mods/example"]
  EX --> KR
```

## Trying it
No documented commands: follow the download page and the wiki.

## Cost and gotchas
Free, requires LÖVE. Read the download section before getting the engine.

## What it is not
Not an official game nor a general-purpose engine.

## Alternatives
None named in the README.

## For you
Skip: amateur game engine, unrelated to data or AI work.
