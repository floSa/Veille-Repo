# markiv/SwiftUI-Shimmer

> A **SwiftUI modifier** that adds a loading shimmer to any view.

## The problem
Signalling loading with an animated skeleton forces you to write the animation yourself.

## What it actually does
`.shimmering()` animates a gradient over the view, with duration, band size, mask, background or overlay mode.
It combines with `.redacted` for skeletons.

## How it is wired
```mermaid
flowchart TD
  P["Package.swift"] --> S["Shimmer.swift"]
  D["podspec"] --> S
  R["README.md"] --> S
  V["vue SwiftUI"] --> S
  S --> G["dégradé animé"]
```

## Trying it
```swift
import Shimmer
Text("SwiftUI Shimmer").shimmering()
```

## Cost and gotchas
Free. Installation through Swift Package Manager or CocoaPods.

## What it is not
It is not a complete skeleton system nor a UIKit solution.

## Alternatives
- UIView-Shimmer: cited for UIKit projects.

## For you
Skip it, unless you have a SwiftUI application: it is a visual effect.
