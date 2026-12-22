# Mijick/Popups

> SwiftUI **library** for popups, alerts, resizable sheets and banners on Apple platforms.

## The problem
Creating custom, stackable popups in SwiftUI takes a lot of code.

## What it actually does
Top, center or bottom positions, stacking, automatic height, scheduled dismissal and gestures, on iOS, macOS, tvOS, watchOS and visionOS.

## How it is wired
```mermaid
flowchart TD
  PS["Package.swift"] --> PU["Sources/Public"]
  PD["MijickPopups.podspec"] --> PU
  PU --> IN["Sources/Internal"]
  T1["Tests PopupID"] --> IN
  T2["Tests PopupStack"] --> IN
```

## Trying it
No documented command: see the library's documentation site.

## Cost and gotchas
Free. No push for over a year, 32 open issues.

## What it is not
Not a complete UI kit, and useless outside the Apple ecosystem.

## Alternatives
not documented

## For you
Skip it: an Apple UI component, unrelated to data or AI.
