# exyte/PopupView

> SwiftUI library for toasts, popups and sheets, for Apple developers.

## The problem
SwiftUI does not provide stackable custom popups.

## What it actually does
`.popup` modifier with positions, animations, auto-dismiss and drag to dismiss.
Display as overlay, sheet or UIWindow.
An example project shows each type.

## How it is wired
```mermaid
flowchart TD
  A1["PublicAPI.swift"] --> A2["PublicModifiers.swift"]
  A2 --> C1["PopupModifier.swift"]
  C1 --> C2["PopupBody.swift"]
  C1 --> U1["WindowManager.swift"]
  C2 --> U2["DragToDismissHelper.swift"]
  A2 --> U4["ScrollPopupModifier.swift"]
```

## Trying it
```swift
.package(url: "https://github.com/exyte/PopupView.git")
```

## Cost and gotchas
Free, MIT. iOS 15 or later; in `.window` mode, `@State` values do not refresh as expected.

## What it is not
Not cross-platform outside Apple.
Version 5 changes the API: plan for a migration.

## Alternatives
- AnchoredPopup: popup that grows out of a button, from the same publisher.

## For you
Skip: iOS interface, with no link to your activities.
