# lucaszischka/BottomSheet

> **A multi-state sliding sheet for SwiftUI applications.**

## The problem
Imitations of the Apple Maps sheet often keep a fixed height or only two states.

## What it actually does
Adds a `.bottomSheet` modifier with any number of positions.
Dynamic heights, relative to the screen or in pixels.
Drag gestures, background blur, dismissal, Apple-style scroll behaviour.

## How it is wired
```mermaid
flowchart TD
  P["BottomSheetPosition.swift"] --> V["BottomSheetView.swift"]
  C["BottomSheetConfiguration.swift"] --> V
  M["ViewModifiers"] --> C
  A["BottomSheet.swift"] --> V
  V --> G["BottomSheetView+Gestures.swift"]
  V --> K["BottomSheetView+Calculations.swift"]
```

## Trying it
No documented shell command apart from `pod install`, after adding `pod 'BottomSheetSwiftUI'` to the Podfile.

```bash
pod install
```

## Cost and gotchas
Requires iOS 13+, Swift 5.5 and Xcode 12.
The Apple-style scrolling can flicker if the content is small; dragging the content interferes with `ScrollView`.

## What it is not
It is not an Apple component: iOS 16 has since added a more or less equivalent one.
It is of no use outside Apple platforms.

## Alternatives
None named in the README.

## For you
Skip it, since an iOS interface component has no role in data or AI work.
