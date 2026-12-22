# rechsteiner/Parchment

> iOS paging navigation library with a scrolling menu, in UIKit and SwiftUI.

## The problem
Building a tab menu synchronized with page swiping is tedious.

## What it actually does
Displays pages with a menu whose indicator follows the scrolling.
Only allocates controllers when needed, which allows infinite data sources (calendar).
Menu, indicator and cells are customizable.

## How it is wired
```mermaid
flowchart TD
  PROT["Protocols"] --> CL["Classes"]
  ST["Structs Page"] --> CL
  EN["Enums"] --> CL
  EX["Example UIKit"] --> CL
  SUI["ExampleSwiftUI"] --> ST
  TST["ParchmentTests"] --> CL
```

## Trying it
```bash
# Aucune commande shell : ajouter au Podfile
pod 'Parchment', '~> 4.0'
```

## Cost and gotchas
Free, iOS 12 and Xcode 14 minimum. `reloadData()` does not work with the infinite source.
Last update in 2024.

## What it is not
Not an Android or cross-platform component.
It is only navigation between pages.

## Alternatives
No alternative named in the README.

## For you
Skip it: an iOS UI component, outside the data and AI field.
