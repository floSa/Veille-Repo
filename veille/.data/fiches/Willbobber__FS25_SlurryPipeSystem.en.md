# Willbobber/FS25_SlurryPipeSystem

> **Farming Simulator 2025 mod** that replaces automatic filling with slurry pipes and pumps.

## The problem
In the base game, you fill a tanker by driving into a zone.
Players who want to simulate real plumbing have nothing.

## What it actually does
You connect pipes and filling arms, start a PTO-driven pump and manage pressure and flow direction.
Slurry thickens, forms a crust and clogs the booms if it is not stirred.
Also handles water, milk, fertiliser, herbicide and multiplayer.

## How it is wired
```mermaid
flowchart TD
  MAN["configs/spsConfigManifest.xml"] --> INIT["scripts/init.lua"]
  INIT --> SCR["scripts"]
  CPL["configs/couplerAnimations.xml"] --> SCR
  SCR --> VEH["vehicles"]
  SCR --> PLC["placeables"]
  VEH --> I3D["i3d"]
```

## Trying it
No install command documented. Only console command cited:
```bash
spsDebug Info on
```

## Cost and gotchas
You need Farming Simulator 2025. In multiplayer, use the release zip: an unzipped folder does not work.
No licence declared, reuse of the code not granted.

## What it is not
Not a library: third-party integration is done by adding an XML block to your own vehicle.
The manifest route is reserved for the mod itself.

## Alternatives
Not documented.

## For you
Skip: a game mod in Lua, with no link to data or AI.
