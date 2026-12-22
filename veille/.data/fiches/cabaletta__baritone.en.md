# cabaletta/baritone

> **Navigation bot** for Minecraft, also usable as a Java library.

## The problem
Moving and mining over long distances in Minecraft is repetitive.

## What it actually does
Computes paths and follows them: `#goto`, `#mine`, `#stop`, elytra flight.
Exposes a Java API in the baritone.api package.
Versions for Forge, Fabric and NeoForge.

## How it is wired
```mermaid
flowchart TD
  MC["Client Minecraft"] --> LM["src/launch : mixins"]
  LM --> CE["src/main : moteur"]
  API["src/api"] --> CE
  FG["forge"] --> CE
  FB["fabric"] --> CE
```

## Trying it
Commands to type in the game chat:
```bash
#goto 1000 500
#mine diamond_ore
#stop
```

## Cost and gotchas
Real requirement: Minecraft Java. LGPL-3.0 to comply with if you integrate it.
Many servers ban bots.

## What it is not
Not an AI-trained agent: it is pathfinding. Nothing outside baritone.api is supported.

## Alternatives
None named as a replacement; MineBot is its predecessor.

## For you
Skip: a playground, at best a curiosity about pathfinding.
