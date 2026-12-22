# Bob74/bob74_ipl

> **FiveM resource** that fills the holes in the GTA V map and customises interiors.

## The problem
Some areas of the map are not loaded by default on a multiplayer server.

## What it actually does
Loads the missing IPLs and exposes functions to modify interiors from other resources.
`client.lua` loads the modules per DLC.
Observers handle the hiding of offices and mansions; the files are in `stream/`.

## How it is wired
```mermaid
flowchart TD
  FX["fxmanifest.lua"] --> CL["client.lua"]
  CL --> CM["lib/common.lua"]
  CL --> GT["gtav/"]
  CL --> GO["gta_online/"]
  FX --> ST["stream/"]
  OB["officeCullHandler.lua"] --> DL["dlc_finance"]
```

## Trying it
```bash
# copier bob74_ipl dans resources, puis dans server.cfg :
start bob74_ipl
```

## Cost and gotchas
A FiveM server and GTA V required. Default values are listed in the wiki.

## What it is not
Not a game mode or a new map.

## Alternatives
None named in the README; the script builds on Mikeeh's.

## For you
Skip: a game server resource, unrelated to data or MLOps.
