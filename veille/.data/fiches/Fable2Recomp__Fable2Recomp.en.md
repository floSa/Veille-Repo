# Fable2Recomp/Fable2Recomp

> **Static recompilation** in progress to port the game Fable 2 to Windows and Linux.

## The problem
Fable 2 never left the Xbox 360: playing it on PC means using an emulator.

## What it actually does
It generates C++ code from the game binary with the ReXGlue SDK, on the GOTY TU1 version. High resolution and high frame rates are announced as plans, not as achieved.

## How it is wired
```mermaid
flowchart TD
  toml["refii.toml"] --> extract["src/extractor"]
  extract --> code["Fable2/src"]
  code --> runtime["src/runtime"]
  shader["src/shader"] --> runtime
  runtime --> godot["Godot/src"]
```

## Trying it
```bash
git clone --recursive https://github.com/Fable2Recomp/Fable2Recomp.git
cd Fable2Recomp
rexglue codegen Fable-2_config.toml
cmake --preset <platform>
cmake --build out/build/<platform>
```

## Cost and gotchas
You need the game files, the ReXGlue SDK, Clang 20, CMake, Ninja and vcpkg.

## What it is not
It is not a finished port, and the game is not supplied.

## Alternatives
None named in the README.

## For you
Skip: game reverse-engineering project, unfinished and outside the data field.
