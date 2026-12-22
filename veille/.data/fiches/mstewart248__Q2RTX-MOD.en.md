# mstewart248/Q2RTX-MOD

> **Fork of Quake II RTX** that adds DLSS and plays Quake, Quake III and Doom 3 with path tracing.

## The problem
Q2RTX handles neither recent DLSS versions nor the content of the 2023 remaster.

## What it actually does
Adds Super Resolution, Ray Reconstruction, frame generation and Reflex via NGX.
Offers four renderers (Direct3D 12, Vulkan, software, OpenGL).
Reads the data of the remasters and of Quake III, with bots, shadows, smoke and volumetric fog.

## How it is wired
```mermaid
flowchart TD
  cmake["CMakeLists.txt"] --> client["src/client"]
  client --> refresh["src/refresh rendu"]
  client --> game["src/baseq2 logique"]
  extern["extern dépendances"] --> refresh
  base["baseq2 matériaux"] --> refresh
  setup["setup installeur"] --> client
```

## Trying it
No command: download `Q2RTX-Overdrive--win64.zip` from the releases, then drop your `pak` files into `baseq2/`.

## Cost and gotchas
You must own the original games. DLSS DLLs to be supplied yourself (310.9.16 or newer). Frame Generation requires an RTX 40, DLSS 5 an RTX 50.

## What it is not
It is not an official NVIDIA product.
The paks and NVIDIA DLLs are not included.

## Alternatives
- Quake II RTX: official base, without the DLSS and remaster additions.
- Q2PRO: modernised engine without path tracing.

## For you
Skip it for work: interesting only for observing DLSS integrations and neural-network denoising.
