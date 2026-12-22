# exekx/FS25_RealisticHarvesting

> **Farming Simulator 25 mod** that simulates combine harvesters' physical load and grain losses.

## The problem
In the base game, a combine drives at full speed with no effort or loss.

## What it actually does
Computes the power required (friction, cutting, threshing, slope) and slows the machine when overloaded.
Adds grain losses, moisture, weeds, wear and per-crop settings.
Provides an in-cab display, a history terminal and four levels of electronics.
Multiplayer is synchronized by network events.

## How it is wired
```mermaid
flowchart TD
MD["modDesc.xml"] --> MN["src/main.lua"]
MN --> MGR["RHM_RealisticHarvestManager.lua"]
MGR --> CMB["rhm_Combine.lua"]
MGR --> CUT["rhm_Cutter.lua"]
MGR --> SET["src/settings"]
GUI["src/gui"] --> SET
NET["src/network"] --> CMB
```

## Trying it
No documented command: copy `FS25_RealisticHarvesting.zip` into the `mods` folder, then enable it.

## Cost and gotchas
You need the game Farming Simulator 25.
GPL-3.0 for any reuse of the code.

## What it is not
Not an agronomic tool: the values serve the game.
The ASABE reference is claimed, not demonstrated in the README.

## Alternatives
None named in the README.

## For you
Skip it, since it is a game mod, even if the power model makes a curious read.
