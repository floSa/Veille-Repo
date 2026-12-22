# slackhq/PanModal

> **Draggable modal sheets for iOS**, aimed at Swift application developers.

## The problem
Building by hand a sheet that slides up from the bottom, with gestures and nested scrolling, takes a lot of delicate code.

## What it actually does
Presents any `UIViewController` as a sheet via `presentPanModal`.
The `PanModalPresentable` protocol sets the short and long heights, and the handover of gestures to an embedded `UIScrollView`.

## How it is wired
```mermaid
flowchart TD
  S["SampleViewController.swift"] --> EXT["UIViewController+PanModalPresenter.swift"]
  EXT --> DEL["PanModalPresentationDelegate.swift"]
  DEL --> CTRL["PanModalPresentationController.swift"]
  DEL --> ANIM["PanModalPresentationAnimator.swift"]
  CTRL --> DIM["DimmedView.swift"]
  CTRL --> CONT["PanContainerView.swift"]
```

## Trying it
No shell command documented. Install via CocoaPods (`pod 'PanModal'`), Carthage or Swift Package Manager.

## Cost and gotchas
Xcode required. Targets iOS 10 and Swift 4.2; the repo is archived, no fixes to expect.

## What it is not
Not a maintained solution for recent iOS versions. Its compatibility with them is not documented.

## Alternatives
None named in the README.

## For you
Skip: an archived iOS interface component, unrelated to data or AI.
