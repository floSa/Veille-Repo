# HansKristian-Work/vkd3d-proton

> **An implementation of Direct3D 12 on top of Vulkan**, to run Windows games under Proton.

## The problem
Direct3D 12 games do not work natively on Linux.

## What it actually does
Provides replacement `d3d12.dll` and `d3d12core.dll`, usable under Wine or Proton.
Translates DXBC and DXIL shaders to SPIR-V and caches them.
A fork of VKD3D focused on game performance and compatibility.
Includes tools for debugging GPU crashes and descriptors.

## How it is wired
```mermaid
flowchart TD
  d3d12["libs/d3d12"] --> core["libs/d3d12core"]
  core --> vkd3d["libs/vkd3d"]
  vkd3d --> shader["libs/vkd3d-shader"]
  vkd3d --> common["libs/vkd3d-common"]
  meson["meson.build"] --> d3d12
  tests["tests"] --> d3d12
```

## Trying it
```bash
git clone --recursive https://github.com/HansKristian-Work/vkd3d-proton
./package-release.sh master /your/target/directory --no-package
```

## Cost and gotchas
GPU with a Vulkan 1.3 driver and specific extensions, preferably a very recent one.
Building requires Meson, glslang, Mingw-w64 and wine.

## What it is not
Not compatible with the standalone API of the original VKD3D, and has no DXGI components of its own (those come from DXVK).
Older drivers are not a priority.

## Alternatives
- VKD3D (WineHQ): the original project, if compatibility with its standalone API matters.

## For you
Skip it for a data / AI / MLOps profile: this is a graphics layer for gaming, with nothing for compute.
