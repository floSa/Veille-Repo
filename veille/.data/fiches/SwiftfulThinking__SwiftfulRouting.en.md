# SwiftfulThinking/SwiftfulRouting

> Programmatic navigation **library** for SwiftUI applications, aimed at iOS developers.

## The problem
SwiftUI navigation is declarative: deciding the destination at runtime forces you to declare everything up front.

## What it actually does
`RouterView` replaces `NavigationStack` and each view receives a router.
It shows screens, alerts, multiple modals, transitions and modules, with queues.
Logging allows event tracking.

## How it is wired
```mermaid
flowchart TD
  RV["RouterView.swift"] --> RVI["RouterViewInternal.swift"]
  RVI --> RVM["RouterViewModel.swift"]
  RVI --> AR["AnyRouter.swift"]
  AR --> RP["RouterProtocol.swift"]
  MR["MockRouter.swift"] --> RP
  RVM --> SCR["Screens"]
```

## Trying it
No command: add the package `https://github.com/SwiftfulThinking/SwiftfulRouting.git` in Xcode, then `import SwiftfulRouting`.

## Cost and gotchas
Free. iOS 17 or later for version 6, iOS 14 for 5.3.6. Swipe-back requires an extension you add yourself.

## What it is not
Not a state manager or a complete architecture.
It relies on UIKit under the hood.

## Alternatives
Not documented in the README.

## For you
Skip it unless you are writing an iOS app: no use for models or data.
