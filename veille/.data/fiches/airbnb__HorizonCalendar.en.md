# airbnb/HorizonCalendar

> Airbnb's declarative calendar component, for iOS application developers.

## The problem
The native calendar is hard to customise for range selections or bespoke layouts.

## What it actually does
It displays months vertically or horizontally, in SwiftUI as in UIKit.
Days, headers, ranges and backgrounds accept custom views.
It handles very long periods by recycling views.
It offers accessibility, right-to-left writing and all Foundation calendars.

## How it is wired
```mermaid
flowchart TD
  cvc["CalendarViewContent.swift"] --> cv["CalendarView.swift"]
  cvr["CalendarViewRepresentable.swift"] --> cv
  cv --> sc["CalendarScrollView.swift"]
  sc --> vip["VisibleItemsProvider.swift"]
  vip --> fp["FrameProvider.swift"]
  vip --> re["ItemViewReuseManager.swift"]
```

## Trying it
No documented shell command: add the package through Swift Package Manager, Carthage or `pod 'HorizonCalendar'`.

## Cost and gotchas
Free; iOS 11, Swift 5 and Xcode 10.2 at minimum.

## What it is not
Not a calendar application or event synchronisation.
iOS only.

## Alternatives
None named in the README.

## For you
Skip: an iOS UI component, outside the data and AI scope.
