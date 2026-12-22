# scier/MetalSplatter

> **Swift library** that displays 3D Gaussian Splatting scenes on iOS, macOS and visionOS.

## The problem
Viewing a trained splat on an Apple device requires writing a Metal renderer.

## What it actually does
Reads PLY, SPZ and .splat via PLYIO and SplatIO, sorts and splits the points into chunks and renders them with Metal shaders, in stereo on Vision Pro. Minimal sample application.

## How it is wired
```mermaid
flowchart TD
  PLY["PLYReader.swift"] --> SIO["SplatIO"]
  SIO --> REN["SplatRenderer.swift"]
  REN --> SORT["SplatSorter.swift"]
  REN --> CH["SplatChunk.swift"]
  REN --> SH["SplatProcessing.metal"]
  APP["MetalKitSceneRenderer.swift"] --> REN
```

## Trying it
No command documented: open `SampleApp/MetalSplatter_SampleApp.xcodeproj`, choose the Release configuration and run.

## Cost and gotchas
Free. You need Xcode, and a developer account for iOS or visionOS. In Debug, loading is more than ten times slower.

## What it is not
It is not a training tool (see Nerfstudio to produce the scenes), and documentation is missing. The Vision Pro app of the same name is not open source.

## Alternatives
None cited as a competitor in the README.

## For you
Keep an eye on it if you work on 3D reconstruction and need to show a result on Apple; otherwise off topic.
