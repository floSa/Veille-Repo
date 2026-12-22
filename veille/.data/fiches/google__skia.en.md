# google/skia

> **2D graphics library** for drawing text, shapes and images.

## The problem
Getting consistent 2D rendering on CPU and GPU across several platforms is complex.

## What it actually does
Exposes its API in `include/`, with CPU rendering and the Ganesh and Graphite GPU backends.
Compiles its shaders with SkSL.
Modules add animations, paragraph layout and CanvasKit.

## How it is wired
```mermaid
flowchart TD
  api["include/core"] --> core["src/core"]
  gpu["include/gpu"] --> back["src/gpu"]
  back --> sksl["src/sksl"]
  mod["modules/skottie"] --> core
  tests["tests/ et gm/"] --> core
```

## Trying it
No command in the README: see https://skia.org.

## Cost and gotchas
Free, BSD-3-Clause. Building goes through GN or Bazel and is not trivial.

## What it is not
Not a charting or data visualization library.
Not a 3D engine.

## Alternatives
None cited in the README.

## For you
Skip: a low-level rendering engine, far from data or AI needs; plotting libraries are enough.
