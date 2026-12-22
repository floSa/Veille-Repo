# PathOfBuildingCommunity/PathOfBuilding

> **Offline character planner** for Path of Exile players.

## The problem
Assessing by hand the effect of a passive, an item or a gem on damage is impractical.

## What it actually does
Computes offence and defence, plans the passive tree, skills and items, imports characters and shares build codes. Lua application with a Windows runtime and automatic updates.

## How it is wired
```mermaid
flowchart TD
  launch["Launch.lua"] --> main["Main.lua"]
  main --> build["Build.lua"]
  imp["ImportTab.lua"] --> build
  build --> calc["Calcs.lua"]
  calc --> off["CalcOffence.lua"]
  calc --> deff["CalcDefence.lua"]
  build --> items["ItemTools.lua"]
```

## Trying it
No documented command: download the installer or the portable zip from the Releases.

## Cost and gotchas
Free. Unsupported modifiers appear in red: the calculations do not cover them.

## What it is not
Not an official game tool or a web application; the estimates remain those of a model.

## Alternatives
None named in the README.

## For you
Skip: a gaming tool, with no professional reuse.
