# AngusJohnson/Clipper2

> Polygon clipping and offsetting **library** in C++, C# and Delphi, for geometry developers.

## The problem
Cleanly computing intersections, unions and offsets of complex polygons by hand is error-prone.
Degenerate cases break homegrown implementations.

## What it actually does
It performs intersection, union, difference and XOR on simple or complex polygons, as well as offsetting.
Code available in C++17, C# and Delphi, exposable through a DLL; third-party ports exist (Go, Rust, Java, TypeScript, WASM).
The author is stepping back: the repository is no longer updated, and the continuation is entrusted to Seth Hillibrand, in C++ only.

## How it is wired
```mermaid
flowchart TD
  core["clipper.core.h"] --> eng["clipper.engine.cpp"]
  core --> off["clipper.offset.cpp"]
  core --> rect["clipper.rectclip.cpp"]
  eng --> tri["clipper.triangulation.cpp"]
  eng --> dll["DLL/CPP_DLL/dllmain.cpp"]
  eng --> cs["CSharp Clipper.Engine.cs"]
  eng --> dp["Delphi Clipper.Engine.pas"]
```

## Trying it
No command documented; the README points to `SimpleClipping` and `Inflate` examples for each language.

## Cost and gotchas
Free, BSL-1.0 license. Requires C++17 compilation, Delphi 7 or later, or .NET for C#.
Do not open issues here: development continues elsewhere.

## What it is not
Not a project abandoned altogether, but this particular repository is frozen. The C# and Delphi versions will not be taken over by the successor.

## Alternatives
- PolyClipping/Clipper2: the maintained successor (C++ only).
- countertype/clipper2-ts: port for TypeScript use.
- larsbrubaker/clipper2-rust: port for a Rust project.

## For you
Worth following if you handle 2D geometry (annotations, zones, masks): take the successor, this repository will receive no more fixes.
