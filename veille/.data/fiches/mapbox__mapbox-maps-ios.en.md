# mapbox/mapbox-maps-ios

> The Mapbox interactive **maps SDK** for native iOS applications.

## The problem
Displaying custom vector maps on iOS requires a specialised rendering engine.

## What it actually does
Applies Mapbox styles to vector tiles and renders them with Metal.
Provides an examples application and test suites.
The README is aimed at contributors and refers elsewhere for usage.

## How it is wired
```mermaid
flowchart TD
  P["Package.swift"] --> M["Sources/MapboxMaps"]
  V["Sources/Vendors"] --> M
  E["Sources/Examples"] --> M
  U["Tests unitaires"] --> M
  X["xcodegen"] --> E
  S["scripts/release"] --> F[".fastlane"]
```

## Trying it
No command in the README.

## Cost and gotchas
Using the Mapbox service requires an account and a token, not detailed in the README. CocoaPods distribution stops in December 2026: migrate to Swift Package Manager.

## What it is not
Not a free SDK in the usual sense: the licence needs checking. Not cross-platform.

## Alternatives
- mapbox/mapbox-gl-native-ios: the former repository, which this one continues.

## For you
Skip it: iOS development, far from data; for analysis maps, stay with Python or the web.
