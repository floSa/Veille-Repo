# SubnauticaNitrox/Nitrox

> Open source **mod** that adds multiplayer to the game Subnautica.

## The problem
Subnautica is single-player: you cannot explore or build together without modification.

## What it actually does
Syncs movement, items, base building, power, vehicles and chat.
From the code, patches injected into the game turn actions into packets sent to a server that holds the world state.
A launcher makes startup easier.

## How it is wired
```mermaid
flowchart TD
  NL["Nitrox.Launcher"] --> NP["NitroxPatcher/Patches"]
  NP --> NC["NitroxClient/GameLogic"]
  NC --> NCC["NitroxClient/Communication"]
  NCC --> PK["Nitrox.Model.Subnautica/Packets"]
  PK --> NS["Nitrox.Server.Subnautica"]
```

## Trying it
No documented command. Download the latest version from the Nitrox website.

## Cost and gotchas
Free, but you need to own Subnautica.
The README describes the mod as being at a very early stage.

## What it is not
Not an official product of the game nor a bug-free experience.
Issue tracking mostly happens on Discord.

## Alternatives
None named in the README.

## For you
Skip it: a video game mod unrelated to data or ML.
