# NVIDIA-RTX/Streamline

> **SDK for integrating** super-resolution and graphics effects into games.

## The problem
Integrating each super-resolution technology separately multiplies the work.

## What it actually does
A single integration loads plugins: DLSS, frame generation, Reflex, NIS.
Provides headers, signed binaries and source code, except for the DLSS-G plugin.

## How it is wired
```mermaid
flowchart TD
  INC["include/ sl.h"] --> CORE["source/core"]
  CORE --> PLG["source/plugins"]
  PLG --> SHD["shaders/"]
  SET["setup.bat et premake.lua"] --> PK["tools/packman"]
  PK --> EXT["external/"]
  EXT --> CORE
```

## Trying it
```bash
setup.bat
./build.bat -production
```

## Cost and gotchas
Windows, Visual Studio and a compatible GPU. The binaries are taken from the releases.
Unsigned, unverified DLLs can be replaced by malicious modules.

## What it is not
It is not a learning model to train.
The DLSS-G plugin cannot be compiled.

## Alternatives
None mentioned in the README.

## For you
Skip it, as it is for real-time rendering and not for model training or inference.
