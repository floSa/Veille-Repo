# uias/Tabman

> **Swift library for paging tab bars in iOS applications.**

## The problem
UIKit offers no paged tab bar with an interactive indicator.
Every team rewrites the same scrolling mechanics.

## What it actually does
A `TabmanViewController`, built on Pageboy, displays pages with one or more bars.
Layout, buttons and indicator are interchangeable through Swift generics.
Child view controller insets are adjusted automatically.

## How it is wired
```mermaid
flowchart TD
  spm["Package.swift"] --> lib["Sources/Tabman"]
  cfg["Tabman.xcconfig"] --> lib
  demo["Sources/iOS"] --> lib
  tests["Sources/TabmanTests"] --> lib
  jazzy[".jazzy.yaml"] --> docs["Docs/"]
```

## Trying it
No documented command: add it through Swift Package Manager in Xcode.

## Cost and gotchas
Free; iOS 14 minimum and Swift 6 with Xcode 16.
UIKit types used as items do not update dynamically.

## What it is not
It is not a SwiftUI component: the documented usage is UIKit.
Bars placed in custom views get no automatic insets.

## Alternatives
No alternative named in the README.

## For you
Skip for a data / AI profile: an iOS interface component unrelated to data or models.
