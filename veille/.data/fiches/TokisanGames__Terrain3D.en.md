# TokisanGames/Terrain3D

> **Editable terrain system** for Godot 4, aimed at game creators.

## The problem
Godot 4 has no built-in tool suited to large sculptable terrains.

## What it actually does
A C++ GDExtension: regions up to 65.5 km per side, 32 textures, levels of detail, instanced foliage, sculpting and painting, heightmap import.

## How it is wired
```mermaid
flowchart TD
  GE["terrain.gdextension"] --> R["register_types.cpp"]
  R --> T["terrain_3d.cpp"]
  T --> DA["terrain_3d_data.cpp"]
  T --> M["terrain_3d_mesher.cpp"]
  T --> I["terrain_3d_instancer.cpp"]
  M --> S["main.glsl"]
  UI["ui.gd"] --> T
```

## Trying it
No command documented: follow the installation instructions in the documentation.

## Cost and gotchas
Free, works with official releases of Godot 4.

## What it is not
Not a world generator nor a tool outside Godot.

## Alternatives
No alternative named in the README.

## For you
Skip: video games; keep in mind only for simulating a 3D environment in Godot.
