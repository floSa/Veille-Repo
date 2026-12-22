# diesel-modding/PAYDAY-2-BeardLib

> PAYDAY 2 **modding library** to add heists and items without writing code.

## The problem
Adding content to the game by hand requires Lua and file manipulation.

## What it actually does
`Core.lua` loads `ModCore`, which reads a mod's XML definition.
Content modules (masks, levels, weapons) are instantiated.
Hooks plug everything into the game.

## How it is wired
```mermaid
flowchart TD
  MT["mod.txt"] --> CR["Core.lua"]
  MX["main.xml"] --> MC["ModCore.lua"]
  CR --> MC
  MC --> MB["ModuleBase.lua"]
  MB --> MG["MaskModule.lua"]
  MB --> ML["LevelModule.lua"]
  HK["GeneralHooks.lua"] --> MC
```

## Trying it
No command: download the stable version from modworkshop.

## Cost and gotchas
You need PAYDAY 2 and SuperBLT. Since version 5.1.0, only 64-bit Diesel 3.0 is supported.

## What it is not
It is not a playable mod in itself.
It is not an engine reusable outside the game.

## Alternatives
No alternative named in the README.

## For you
Skip it: game modding; the declarative XML definition is nothing new.
