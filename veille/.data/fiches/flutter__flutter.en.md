# flutter/flutter

> **Google's SDK** for building mobile, web and desktop applications from a single code base.

## The problem
Maintaining a separate application for iOS, Android, web and desktop multiplies code, teams and interface discrepancies.

## What it actually does
You write in Dart with a widget library, and an engine draws every pixel via Skia or Impeller.
Compilation targets native ARM and x64, JavaScript and WebAssembly.
Hot reload keeps the state; native code is called through FFI or platform channels.

## How it is wired
```mermaid
flowchart TD
  dev(("App Developer")) --> app["Flutter App"]
  app --> widgets["Widgets"]
  widgets --> engine["engine.h"]
  engine --> raster["rasterizer.h"]
  engine --> embedder["embedder.h"]
  engine --> target(("Target Device"))
```

## Trying it
```bash
flutter upgrade
```
The README points to the site for installation.

## Cost and gotchas
Free, but the tool downloads the Dart SDK from Google's servers and using it means accepting Google's terms. More than 13,000 open issues.

## What it is not
Not a tool for data interfaces in Python: you have to learn Dart. Widgets are drawn by Flutter, not taken from the system's native components.

## Alternatives
No alternative repository named in the README.

## For you
Worth knowing if a model has to be embedded in a mobile application; for a demo or a data dashboard, learning Dart costs too much.
