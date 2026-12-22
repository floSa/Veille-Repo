# AppPear/ChartView

> **Composable SwiftUI charts** for iOS applications, aimed at Swift developers.

## The problem
Getting customizable, interactive charts in SwiftUI requires writing axes, grid and gestures yourself.

## What it actually does
Line, bar and combined charts assembled through modifiers, with interaction, streaming data sources and a performance mode for large volumes. Version 2.0.0 breaks with the 1.x API.

## How it is wired
```mermaid
flowchart TD
  pkg["Package.swift"] --> src["Sources/SwiftUICharts"]
  src --> priv["PrivacyInfo.xcprivacy"]
  tests["Tests/SwiftUIChartsTests"] --> src
  ex["Examples/SwiftUIChartsShowcase"] --> src
  wiki["docs/wiki"] --> src
```

## Trying it
No command documented: add `https://github.com/AppPear/ChartView` in Swift Package Manager, tag `2.0.0`.

## Cost and gotchas
Free. iOS 13 or later; migrating from 1.x is breaking and the old types must no longer be used.

## What it is not
Not an analytics visualization library: display inside an Apple application only.

## Alternatives
None named in the README.

## For you
Skip it for data work: your charts are made in Python or on the web, not in Swift.
