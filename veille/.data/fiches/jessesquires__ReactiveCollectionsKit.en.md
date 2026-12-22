# jessesquires/ReactiveCollectionsKit

> **Swift library for driving iOS UICollectionViews declaratively, aimed at developers.**

## The problem
With `UICollectionViewDiffableDataSource`, UIKit handles item identity but not changes to their content.
You have to track modified properties yourself and reload the affected cells.

## What it actually does
You describe the collection with immutable view models (cells, sections, supplementary views).
The `CollectionViewDriver` compares with the old model, computes the snapshot and animates the update.
Cell registration and reuse are automatic. No third-party dependency; no `UITableView`.

## How it is wired
```mermaid
flowchart TD
  cvm["CollectionViewModel.swift"] --> svm["SectionViewModel.swift"]
  svm --> cell["CellViewModel.swift"]
  cvm --> drv["CollectionViewDriver.swift"]
  drv --> dds["DiffableDataSource.swift"]
  dds --> snap["DiffableSnapshot.swift"]
  drv --> reg["ViewRegistration.swift"]
```

## Trying it
No shell command documented. You add it via Swift Package Manager (`.package(url: "https://github.com/jessesquires/ReactiveCollectionsKit.git", from: "0.1.0")`) or via Xcode.

## Cost and gotchas
Free (MIT). Requires iOS 16+, Swift 6, Xcode 26 and SwiftLint.
Do not call `reloadData()` or the collection's delegate or data source methods.

## What it is not
Neither a SwiftUI library nor a way to manage `UITableView` tables.
The version cited for installation is 0.1.0.

## Alternatives
- jessesquires/ReactiveCollectionsKit is presented as a successor to IGListKit: the latter remains the option for Objective-C code.
- ReactiveLists: an older declarative predecessor, on old UIKit APIs.
- JSQDataSourcesKit: an abandoned predecessor, without diffing.

## For you
Skip: it is iOS interface work in Swift, unrelated to data, AI or MLOps.
