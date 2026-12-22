# aras-p/UnityGaussianSplatting

> 3D Gaussian Splatting rendering in Unity, for viewing captured scenes.

## The problem
3D Gaussian Splatting models coming from research do not display natively in Unity.

## What it actually does
Loads PLY or SPZ files, sends them to the GPU, sorts and draws them.
Supports the BiRP, URP and HDRP pipelines, with example projects.
Offers sorted or stochastic rendering, and cameras described in JSON.

## How it is wired
```mermaid
flowchart TD
  PLY["PLYFileReader.cs"] --> DATA["GaussianSplatData.cs"]
  SPZ["SPZFileReader.cs"] --> DATA
  DATA --> REND["GaussianSplatRenderer.cs"]
  REND --> SORT["GpuSorting.cs"]
  REND --> SHD["GaussianSplats.shader"]
  URP["URPFeature"] --> COMP["GaussianComposite.shader"]
```

## Trying it
No documented command: open `projects/GaussianExample` in Unity.

## Cost and gotchas
GPU with D3D12, Metal or Vulkan; DX11 does not work. About 4.8 GB of VRAM on the reference scene for the official viewer.
The author announces no further significant development.

## What it is not
Not a splat training tool, only a display engine.
Mobile and web untested; research after 2023 is absent.

## Alternatives
No alternative repository named in the README.

## For you
A good base for showing 3D reconstructions from computer vision, without expecting further developments.
