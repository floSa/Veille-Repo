# WenchaoD/FSPagerView

> **A page scrolling component** for iOS and tvOS: banners, showcases, welcome screens.

## The problem
Writing an infinite, automatic, animated carousel on `UICollectionView` is repetitive.
3D transitions require a custom layout.

## What it actually does
Offers infinite and automatic scrolling, horizontal or vertical, with customisable cells.
Provides nine transformations (fade, zoom, cube, cover flow) and a configurable page indicator.
Used from Swift and Objective-C, through code or Interface Builder.

## How it is wired
```mermaid
flowchart TD
  pv["Sources/FSPagerView.swift"] --> cv["FSPagerCollectionView.swift"]
  cv --> lay["FSPageViewLayout.swift"]
  lay --> tr["FSPageViewTransformer.swift"]
  pv --> cell["FSPagerViewCell.swift"]
  pv --> pc["FSPageControl.swift"]
  oc["FSPagerViewObjcCompat.m"] --> pv
```

## Trying it
Install via CocoaPods (`pod 'FSPagerView'`), Carthage (`github "WenchaoD/FSPagerView"`) or by copying the `Sources` folder.
No shell command in the README.

## Cost and gotchas
Free; requires Xcode. Last push in early 2025 and 184 open issues: compatibility with recent iOS to be tested.

## What it is not
It is not a SwiftUI component.
It is not an actively maintained project.

## Alternatives
No alternative named in the README.

## For you
Skip: an iOS interface component, outside the data, AI and MLOps field.
