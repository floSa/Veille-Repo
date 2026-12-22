# pujiaxin33/JXSegmentedView

> **Scrolling segmented view with linked pages, for iOS apps in Swift.**

## The problem
The scrolling category bars of mobile apps are not provided by UIKit.
Syncing the bar and the content is tedious.

## What it actually does
A segmented view shows titles, images, numbers or dots depending on the chosen data source.
Indicators follow a common protocol and are extensible.
A container loads lists on demand and manages their lifecycle.

## How it is wired
```mermaid
flowchart TD
  sv["JXSegmentedView.swift"] --> ds["JXSegmentedBaseDataSource.swift"]
  ti["JXSegmentedTitleDataSource"] --> ds
  ds --> cell["JXSegmentedBaseCell.swift"]
  sv --> proto["JXSegmentedIndicatorProtocol.swift"]
  line["JXSegmentedIndicatorLineView.swift"] --> proto
  sv --> lc["JXSegmentedListContainerView.swift"]
```

## Trying it
```bash
pod repo update
pod install
```

## Cost and gotchas
Free; iOS 9 and Swift 5 announced, after adding the pod to the Podfile.
The data source must be retained by a property, otherwise it is released.

## What it is not
It is not SwiftUI.
The documentation is mainly in Chinese, despite an announced English document.

## Alternatives
- JXCategoryView: the Objective-C version.

## For you
Skip it: a low-activity iOS UI component, unrelated to a data / AI profile.
