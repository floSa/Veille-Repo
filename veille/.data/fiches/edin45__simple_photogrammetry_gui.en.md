# edin45/simple_photogrammetry_gui

> **Desktop interface** that turns a folder of photos into a textured 3D mesh.

## The problem
Chaining OpenMVS, COLMAP and texturing on the command line is complex.
So is installing the dependencies.

## What it actually does
You pick an image folder and an output folder, then you get `textured.obj`.
The Flutter application chains resizing, reconstruction, decimation and texturing.
Windows, Linux AppImage and Nix packages, with a CUDA or CPU variant.

## How it is wired
```mermaid
flowchart TD
  M["lib/main.dart"] --> S["lib/scanningScreen"]
  S --> R["lib/runCommand.dart"]
  R --> RES["python/resizeImages"]
  RES --> O["openmvs"]
  O --> D["python/decimateMesh.py"]
  D --> T["texrecon"]
```

## Trying it
```sh
nix run .#cuda
nix run .#cpu
```

## Cost and gotchas
A lot of disk space for output. The CUDA variant requires an Nvidia GPU compatible with CUDA 12.9; a CPU variant exists.
The Linux Docker build is experimental.

## What it is not
It is not a new reconstruction algorithm: it is an interface over existing tools.
The Nix build is limited to Linux x86-64.

## Alternatives
No alternative named in the README.

## For you
Worth watching: a shortcut to produce test meshes in 3D vision without assembling the chain by hand.
