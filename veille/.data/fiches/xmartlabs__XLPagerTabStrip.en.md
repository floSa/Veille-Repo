# xmartlabs/XLPagerTabStrip

> An **iOS container controller** for switching between child screens with swipeable tabs.

## The problem
Reproducing an Android-style swipeable tab bar on iOS means handling gestures, indicator and controller lifecycle yourself.

## What it actually does
A base class handles scrolling between child controllers and the indicator progress.
Four variants: button bar, plain bar, segmented control, Twitter style.
Each child provides a title or image via `IndicatorInfoProvider`.
Styles and behaviour (progressive or all at once) are set through properties.

## How it is wired
```mermaid
flowchart TD
  INFO["IndicatorInfo.swift"] --> PTS["PagerTabStripViewController.swift"]
  BEH["PagerTabStripBehaviour.swift"] --> PTS
  PTS --> BBTN["ButtonBarPagerTabStripViewController.swift"]
  PTS --> BAR["BarPagerTabStripViewController.swift"]
  PTS --> SEG["SegmentedPagerTabStripViewController.swift"]
  BBTN --> BBV["ButtonBarView.swift"]
  BBV --> BBC["ButtonBarViewCell.swift"]
```

## Trying it
```bash
pod 'XLPagerTabStrip', '~> 9.0'
github "xmartlabs/XLPagerTabStrip" ~> 9.0
```
The first line goes in the Podfile, the second in the Cartfile. SPM is also supported.

## Cost and gotchas
Free (MIT). Requires iOS 9.3+ and Xcode 10.2+, hence a Mac. Style settings must be set before `super.viewDidLoad()`.

## What it is not
It is not a SwiftUI library: the README points to PagerTabStripView for that.
The last push dates from November 2023, with 314 open issues.

## Alternatives
- PagerTabStripView: the same idea written in SwiftUI.

## For you
Skip: an iOS interface component, unrelated to data, AI or MLOps work.
