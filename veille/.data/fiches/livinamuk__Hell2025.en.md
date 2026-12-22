# livinamuk/Hell2025

> **Homemade C++ engine for a split-screen horror game, a development diary.**

## The problem
Exploring real-time global illumination yourself, which off-the-shelf engines hide.
The need is above all the author's.

## What it actually does
It renders a scene with direct and indirect lighting using a point cloud and compute shaders.
Skeletal animation, PhysX physics and a built-in map editor.
The editor is reported as very unstable; according to the author, the README has not been updated for two years.

## How it is wired
Diagram described from the solution and the README.
```mermaid
flowchart TD
  sln["Hell2025.sln"] --> vcx["Hell2025.vcxproj"]
  vcx --> rend["Rendu OpenGL"]
  vcx --> phys["PhysX"]
  vcx --> edit["Éditeur de cartes"]
  vcx --> log["ConsoleLog.txt"]
```

## Trying it
```bash
git clone https://github.com/livinamuk/Hell2025.git
```

## Cost and gotchas
Visual Studio solution, to be run in Release configuration; a GPU is required.
Older commits used Git LFS.

## What it is not
It is not a reusable or documented engine.
Without a licence, the code cannot be reused.

## Alternatives
No alternative named in the README.

## For you
Skip it: a personal rendering project, with no licence or documentation, outside data / AI.
