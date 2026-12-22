# erincatto/box2d

> **2D physics engine in C** for games, with cross-platform determinism.

## The problem
Simulating collisions, contacts and joints stably takes years of tuning.

## What it actually does
The `box2d.h` API drives a world: the broad phase finds nearby pairs, contacts compute the manifolds, the solver resolves contacts and joints in parallel with SIMD.
Recording, replay, snapshots and ray cast queries.

## How it is wired
```mermaid
flowchart TD
  API["box2d.h"] --> W["physics_world.c"]
  W --> BP["broad_phase.c"]
  BP --> C["contact.c, manifold.c"]
  C --> S["solver.c"]
  J["joint.c"] --> S
  S --> SCH["scheduler.c, simd.c"]
```

## Trying it
```bash
cmake --preset linux-release
cmake --build --preset linux-release
```

## Cost and gotchas
Free, MIT. C17 compiler for the library, C++20 for the samples.
AVX2 or Neon used; automatic SSE2 fallback.

## What it is not
It is neither a game engine nor a 3D engine.
The graphical samples are a demonstration, not a rendering framework.

## Alternatives
No alternative named in the README.

## For you
Watch: determinism and replay make it a good simulator for a 2D reinforcement learning project.
