# scenee/FloatingPanel

> **iOS component** for an Apple Maps-style sliding panel, for Swift developers.

## The problem
Reproducing a sliding panel with anchors, scroll tracking and gestures without Auto Layout conflicts takes a long time to write.

## What it actually does
A container controller with anchors (full, half, tip), four positions, multiple panels, modal presentation and scroll view tracking. Usable from UIKit, SwiftUI and Objective-C. Behaviour and layout are customizable.

## How it is wired
```mermaid
flowchart TD
  sui["Sources/SwiftUI/FloatingPanelView.swift"] --> ctl["Sources/Controller.swift"]
  ctl --> core["Sources/Core.swift"]
  core --> layout["Sources/Layout.swift"]
  core --> behav["Sources/Behavior.swift"]
  ctl --> surf["Sources/SurfaceView.swift"]
  ctl --> back["Sources/BackdropView.swift"]
```

## Trying it
```bash
pod 'FloatingPanel'
```
Or via Swift Package Manager: `.package(url: "https://github.com/scenee/FloatingPanel", from: "3.2.4")`.

## Cost and gotchas
Free. Swift 5 or later and iOS 15 or later; you need an Apple environment (Xcode).

## What it is not
Not a cross-platform component: iOS only. It is not Apple's native sheet but a third-party reimplementation.

## Alternatives
None named in the README.

## For you
Skip: this is iOS interface work, unrelated to data or models.
