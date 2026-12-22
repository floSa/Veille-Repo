# jrouwe/JoltPhysics

> Multicore **C++ physics engine** for rigid bodies and collisions, intended for games and VR.

## The problem
Existing engines get in the way of concurrent access to physics data and background loading.

## What it actually does
Simulates rigid bodies, constraints, ragdolls, vehicles, soft bodies and hair on GPU.
Collision queries run in parallel with additions and simulation.
The simulation is deterministic, which allows replication through inputs alone.
Depends only on the standard library, without RTTI or exceptions.

## How it is wired
```mermaid
flowchart TD
  CORE["Jolt/Core"] --> PHY["Jolt/Physics"]
  MATH["Jolt/Math"] --> PHY
  GEO["Jolt/Geometry"] --> PHY
  PHY --> TF["TestFramework"]
  SA["Samples"] --> TF
  PHY --> JV["JoltViewer"]
```

## Trying it
No command documented in the README: see the HelloWorld example and the Build section.

## Cost and gotchas
Free. Visual Studio 2022+, Clang 16+ or GCC 12+, C++17; SSE2 minimum on x86.

## What it is not
Not a game engine nor a scientific simulator: the author speaks of approximations for games and VR.

## Alternatives
No alternative named in the README.

## For you
Skip unless you are building a homemade simulation environment, since the Python bindings cited are third-party.
