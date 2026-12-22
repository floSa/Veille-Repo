# lambertjamesd/n64brew2025

> Nintendo 64 game in C made for a game jam, with an export pipeline from Blender.

## The problem
Creating an N64 game requires converting models, levels and sounds to the console's formats.

## What it actually does
The Makefile exports the Blender levels through Python scripts, then compiles the engine with libdragon and tiny3d.
`main.c` launches the scene, which orchestrates rendering, collisions, player and cutscenes.
Audio options are set with text files next to the sounds.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> ME["tools/mesh_export/scene.py"]
  MK --> MAIN["src/main.c"]
  MAIN --> SCN["src/scene/scene.c"]
  SCN --> REN["render_scene.c"]
  SCN --> COL["collision_scene.c"]
  SCN --> PL["src/player/player.c"]
```

## Trying it
```bash
docker build . -t n64brew2025
docker run -v ./:/n64brew2025 -it --rm n64brew2025 make
```

## Cost and gotchas
Without Docker, you need libdragon (preview branch), tiny3d and Blender 4.5.8 with the `BLENDER_4` variable.

## What it is not
It is not a documented reusable engine: it is a jam entry.

## Alternatives
No alternative named in the README.

## For you
Skip it: a retro console game, nothing for data or AI.
