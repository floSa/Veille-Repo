# BigWigsMods/BigWigs

> **World of Warcraft addon announcing boss mechanics to raid players.**

## The problem
In raids, mechanics follow one another too fast to be tracked without alerts.

## What it actually does
One module per encounter triggers messages, timer bars and sounds.
Plugins handle the display, options the configuration and eleven languages the translation.

## How it is wired
```mermaid
flowchart TD
  TC["BigWigs.toc"] --> LD["Loader.lua"]
  LD --> CR["Core/Core.lua"]
  CR --> BP["BossPrototype.lua"]
  CR --> PP["PluginPrototype.lua"]
  BP --> RD["modules de boss"]
  PP --> PL["Bars Messages Sound"]
```

## Trying it
No command documented. Installation through the download links in the README.

## Cost and gotchas
Requires the World of Warcraft game.
Five-player dungeons also need LittleWigs.

## What it is not
Covers neither battleground timers nor raid management.
No licence declared.

## Alternatives
- LittleWigs: companion for five-player and solo content.
- Capping: battleground timers.
- oRA3: raid management.

## For you
Skip: a Lua game addon with no professional use for data.
