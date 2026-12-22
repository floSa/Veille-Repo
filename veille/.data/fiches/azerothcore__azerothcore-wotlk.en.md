# azerothcore/azerothcore-wotlk

> **C++ MMORPG server reproducing WoW 3.3.5a, for creating modular private servers.**

## The problem
Hosting a persistent game world compatible with this client requires a complete server: authentication, maps, combat, quests.
Writing it yourself is out of reach.

## What it actually does
Provides an authentication server and a world server backed by a database.
Simulates players, items, maps, quests and loot.
Extends through community modules; changes go through continuous integration before merging.

## How it is wired
```mermaid
flowchart TD
  J["Joueur"] --> AUTH["authserver/Main.cpp"]
  J --> WORLD["worldserver/Main.cpp"]
  WORLD --> MAP["MapMgr.h"]
  WORLD --> MOD["modules"]
  WORLD --> DB["DatabaseEnv.h"]
  SAVE["PlayerStorage.cpp"] --> DB
```

## Trying it
No command documented in the README; installation is described in the external wiki.

## Cost and gotchas
C++ compilation and a database to administer; hardware requirements not documented.
Running a World of Warcraft private server raises a legal question with respect to Blizzard, which the README does not address.

## What it is not
Not a ready-to-play game: neither client nor Blizzard assets in what the README describes.
Not a general-purpose game engine.

## Alternatives
None cited in the README as a competing choice; MaNGOS, TrinityCore and SunwellCore are mentioned as origins of the code.

## For you
Skip for data and AI; only a testing ground for agents in a persistent world would justify the detour.
