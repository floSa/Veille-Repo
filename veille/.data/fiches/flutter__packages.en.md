# flutter/packages

> **Official packages** from the Flutter team, for developers of cross-platform applications.

## The problem
Camera, files, maps or an embedded browser require different native code on each platform.

## What it actually does
Gathers the sources of packages published on pub: `camera`, `go_router`, `video_player`, `webview_flutter`, `shared_preferences` and others.
Each package links Flutter to the native Android, iOS or Windows APIs and returns results and events.
Issues are filed in the main Flutter repository.

## How it is wired
```mermaid
flowchart TD
  app["Application Flutter"] --> cam["packages/camera"]
  app --> maps["packages/google_maps_flutter"]
  app --> file["packages/file_selector"]
  app --> web["packages/webview_flutter"]
  cam --> java["CameraPlugin.java"]
  cam --> swift["CameraPlugin.swift"]
```

## Trying it
No command documented: the README points to the `packages` folder and to pub.

## Cost and gotchas
Free, BSD-3-Clause. Google Maps and advertising rely on Google services with their own terms.

## What it is not
It is not the Flutter framework, which lives in another repository.
It is not a catalogue of third-party packages.

## Alternatives
None named in the README.

## For you
Ignore it: useful only if you develop a Flutter application.
