# Juanpe/SkeletonView

> **A Swift library** that displays animated skeletons over iOS views during loading.

## The problem
During a network request, the user sees an empty screen or a simple wait indicator.
They do not know what content is coming or how it will be laid out.

## What it actually does
You mark views `isSkeletonable`, then call `showSkeleton` in solid, gradient or animated form.
The recursion walks the view tree; builders create animated layers (`SkeletonLayer`).
`UITableView` and `UICollectionView` go through dedicated data source protocols.
Colors, simulated text lines and transitions are adjustable, by code or Interface Builder.

## How it is wired
```mermaid
flowchart TD
  SV["API/SkeletonView.swift"] --> UX["Internal/UIKitExtensions"]
  CP["Collections/TableViews"] --> UX
  UX --> FH["SkeletonFlowHandler.swift"]
  FH --> TN["SkeletonTreeNode.swift"]
  FH --> LB["SkeletonLayerBuilders"]
  LB --> SL["SkeletonLayer.swift"]
  AP["SkeletonAppearance.swift"] --> SL
```

## Trying it
```bash
pod 'SkeletonView'
github "Juanpe/SkeletonView"
```
The first line goes in the Podfile, the second in the Cartfile; Swift Package Manager is also documented.

## Cost and gotchas
Free, but you need Xcode and an iOS or tvOS 9+ project. The container must be `isSkeletonable`, otherwise the recursion stops.
With automatic-height cells, `estimatedRowHeight` is mandatory.

## What it is not
Neither a loading manager nor a cross-platform tool: it only does the UIKit visual dressing.
The README does not document use with SwiftUI.

## Alternatives
No alternative named in the README.

## For you
Skip it, since it is an iOS interface component unrelated to data, AI or MLOps.
