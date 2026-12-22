# aheze/Popovers

> **Popover library** for iOS, in SwiftUI or UIKit, with no dependencies.

## The problem
iOS system popovers and menus offer little customisation, and `Menu` only exists from iOS 14.

## What it actually does
Displays any view above the content, attached to a source or as picture-in-picture.
Handles multiple popovers, transitions, gesture dismissal and VoiceOver accessibility.
Provides alert and menu templates, compatible with iOS 13.

## How it is wired
```mermaid
flowchart TD
  MD["Modifiers.swift"] --> PO["Popover.swift"]
  PO --> PA["Popover+Attributes.swift"]
  PA --> PP["Popover+Positioning.swift"]
  PO --> PM["PopoverModel.swift"]
  PM --> PW["PopoverWindows.swift"]
  MN["Menu.swift"] --> PO
```

## Trying it
No shell command: add `https://github.com/aheze/Popovers` via Swift Package Manager, or `pod 'Popovers'`.

## Cost and gotchas
Free, MIT, iOS 13+. Passing a variable without a `Binding` can prevent the popover from updating.

## What it is not
Not cross-platform.
Not actively maintained: last push in February 2025.

## Alternatives
No alternative named in the README.

## For you
Skip: an iOS UI component, unrelated to data.
