# UPBGE/upbge

> **Fork** of Blender keeping and improving its game engine, for 3D creators.

## The problem
Blender removed its game engine starting with version 2.8.

## What it actually does
Maintains the game engine inside Blender, with Bullet physics, Audaspace audio and a standalone player, regularly merging the official changes.

## How it is wired
```mermaid
flowchart TD
  CR["source/creator"] --> B["source/blender"]
  B --> G["source/gameengine"]
  G --> P["source/blenderplayer"]
  G --> BU["extern/bullet2"]
  G --> AU["extern/audaspace"]
  B --> CY["intern/cycles"]
```

## Trying it
No command documented.

## Cost and gotchas
Free; volunteer team. Building a Blender fork takes a long time.

## What it is not
Not the official Blender, which no longer has a game engine.

## Alternatives
not documented

## For you
Skip, except for interactive 3D simulation: for synthetic data, the need for a game engine remains to be proven.
