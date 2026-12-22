# doodlum/skyrim-community-shaders

> **SKSE plugin adding graphics effects to Skyrim, documented here for people who compile it.**

## The problem
Skyrim's original rendering is limited. Adding effects requires modifying the engine and its shaders.

## What it actually does
`src/` contains the deferred rendering, the `src/Features` modules and a menu. Each module has its resources in `features/` and its HLSL shaders in `package/Shaders`. CMake and vcpkg compile and package everything, as a full package or per feature.

## How it is wired
```mermaid
flowchart TD
  VC["vcpkg.json"] --> CM["CMakeLists.txt"]
  CM --> DEF["src/Deferred.cpp"]
  FEA["src/Features"] --> DEF
  FEA --> SH["package/Shaders"]
  FD["features/"] --> FEA
  MEN["src/Menu"] --> FEA
```

## Trying it
```bash
git clone https://github.com/doodlum/skyrim-community-shaders.git --recursive
cd skyrim-community-shaders
cmake --preset ALL
cmake --build --preset ALL
```

## Cost and gotchas
Windows, Visual Studio Community 2026, CMake 4.2+, vcpkg at the `vcpkg.json` commit, and Address Library for SKSE on the player side. The Docker build requires Windows containers.

## What it is not
Not a graphics library reusable outside the game. The GPL-3.0 license has modding exceptions, and the logo is not covered.

## Alternatives
None named in the README.

## For you
Skip it, since this is C++ and HLSL rendering tied to a single game, unrelated to data or AI.
