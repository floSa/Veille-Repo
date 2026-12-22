# ZeroK-RTS/Zero-K

> **Open source real-time strategy game**, with physical projectiles, on the Spring engine.

## The problem
Commercial strategy games are closed and hard to modify.
Here, all the game's behaviour is readable and modifiable.

## What it actually does
The repository contains only the game module, scripted in Lua.
The unit and weapon definitions are brought to life by the LuaRules gadgets; the interface lives in LuaUI.
The lobby, art sources and tools are in other repositories.

## How it is wired
```mermaid
flowchart TD
  modinfo["modinfo.lua"] --> gamedata["gamedata"]
  gamedata --> units["units"]
  units --> weapons["weapons"]
  units --> rules["LuaRules/Gadgets"]
  ui["LuaUI/Widgets"] --> rules
  rules --> scripts["scripts d'animation"]
  units --> obj["Objects3d"]
```

## Trying it
No documented command. To play, download the lobby from zero-k.info.

## Cost and gotchas
Free, GPL-2.0. The repository alone is not enough to start a match.

## What it is not
It is not a game engine: Spring is what runs it.
It is not a learning environment for agents, nothing of the kind is documented.

## Alternatives
None named in the README.

## For you
Skip it for work, as it is a game and no interface for AI is described.
