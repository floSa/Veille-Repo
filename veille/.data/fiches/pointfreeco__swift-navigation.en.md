# pointfreeco/swift-navigation

> State-driven navigation tools for SwiftUI, UIKit and AppKit.

## The problem
Several navigation optionals allow invalid states; UIKit is not state-driven.

## What it actually does
Navigation from a single enum, with two-way bindings.
`observe` updates the interface when the model changes.
Works from iOS 13 thanks to Perception.

## How it is wired
```mermaid
flowchart TD
  OB["Observe.swift"] --> UB["UIBinding.swift"]
  M["CaseBindableMacro"] --> UB
  UB --> SU["SwiftUINavigation"]
  UB --> UK["UIKitNavigation"]
  UB --> AK["AppKitNavigation"]
  SU --> CS["CaseStudies"]
```

## Trying it
Add the package in Package.swift:
```bash
# .package(url: "https://github.com/pointfreeco/swift-navigation", from: "2.0.0")
```

## Cost and gotchas
Swift required. No tooling provided for non-Apple platforms for now.

## What it is not
Not a complete architecture framework.

## Alternatives
None named in the README.

## For you
Skip it: Apple app development, out of scope.
