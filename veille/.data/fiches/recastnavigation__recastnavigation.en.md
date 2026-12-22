# recastnavigation/recastnavigation

> **Navigation mesh generation and pathfinding for games, in C++.**

## The problem
Moving characters around a 3D level requires a walkable mesh, which is slow to build by hand.

## What it actually does
Recast voxelizes the geometry, filters unwalkable areas and produces the navmesh. Detour computes paths, DetourCrowd handles crowds, DetourTileCache handles tiled loading. No dependencies, with a demo.

## How it is wired
```mermaid
flowchart TD
  rast["RecastRasterization.cpp"] --> reg["RecastRegion.cpp"]
  reg --> mesh["RecastMesh.cpp"]
  mesh --> nav["DetourNavMesh.cpp"]
  nav --> query["DetourNavMeshQuery.cpp"]
  query --> crowd["DetourCrowd.cpp"]
  demo["RecastDemo main.cpp"] --> rast
```

## Trying it
No command in the README: see BuildingAndIntegrating.md and Sample_SoloMesh.cpp.

## Cost and gotchas
A C++98 compiler is enough for Recast and Detour. Zlib license. The engine integration still has to be written.

## What it is not
Not a game engine nor a behavior AI: navigation only.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you simulate agents in a 3D environment, where it would provide path planning.
