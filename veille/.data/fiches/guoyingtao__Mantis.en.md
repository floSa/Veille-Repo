# guoyingtao/Mantis

> **A Swift image cropping library for iOS applications.**

## The problem
Reproducing the cropping of the Photos application (rotation, shapes, perspective) takes a long time.

## What it actually does
Cropping with rotation, flipping, ratios and various shapes.
Perspective correction, undo and redo.
Serializable `CropInfo` to replay a crop offline.
`MantisCore` applies this crop on macOS.

## How it is wired
```mermaid
flowchart TD
  P["Package.swift"] --> M["Sources/Mantis"]
  P --> C["Sources/MantisCore"]
  M --> C
  E["MantisSwiftUIExample"] --> M
  T["Tests/MantisTests"] --> M
  TC["Tests/MantisCoreTests"] --> C
```

## Trying it
No documented shell command. Add `https://github.com/guoyingtao/Mantis-spm.git` via Swift Package Manager.

## Cost and gotchas
iOS 17+, Xcode 16+. Version 4.0 drops CocoaPods and Carthage.

## What it is not
It is not a full image editor nor a cropping interface on macOS.

## Alternatives
None named in the README.

## For you
Skip outside an iOS application, since interactive cropping is of no use to a server-side batch image pipeline.
