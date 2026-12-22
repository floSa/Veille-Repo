# flame-engine/flame

> **Game engine** built on Flutter.

## The problem
Flutter provides neither a game loop nor collisions nor sprites.

## What it actually does
Brings a game loop, a component system, effects, particles and collisions.
Handles gestures, images, animations and sprite sheets.
Bridge packages add audio, physics, Tiled maps, Rive or Lottie.
An experimental 3D package exists.

## How it is wired
```mermaid
flowchart TD
  core["packages/flame"] --> audio["flame_audio"]
  core --> phys["flame_forge2d"]
  core --> tiled["flame_tiled"]
  core --> ex["examples/"]
  core --> doc["doc/"]
  ci[".github/workflows"] --> core
```

## Trying it
No command in the README: see docs.flame-engine.org and the online examples.

## Cost and gotchas
Free, MIT. Flutter required. The main branch documentation is ahead of that of the released version.

## What it is not
Not a visual game editor.
3D remains experimental.

## Alternatives
- awesome-flame: a list of resources, not a competing engine; no other engine is cited.

## For you
Ignore it: mobile game development, unrelated to data or AI.
