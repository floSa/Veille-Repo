# SFSafeSymbols/SFSafeSymbols

> **Type-safe access** to Apple's SF Symbols icons, for Swift developers.

## The problem
Symbol names as strings cause typos and crashes depending on the system version.

## What it actually does
Exposes each symbol as an `SFSymbol` value annotated with its availability, with in-code documentation, rename warnings and localisations. A generator produces the sources; the symbols are checked in continuous integration.

## How it is wired
```mermaid
flowchart TD
  A["SymbolsGenerator"] --> B["Sources/SFSafeSymbols"]
  C["Package.swift"] --> B
  D["podspec"] --> B
  E["Tests"] --> B
  F["Makefile"] --> A
```

## Trying it
```bash
swift package update
carthage update
pod install
```

## Cost and gotchas
Features effective from iOS 13 and macOS 11. Serialising a symbol loses its explicit static localisation.

## What it is not
Not an icon set: the drawings come from the Apple system, with their terms of use.

## Alternatives
None mentioned in the README.

## For you
Skip: only useful when developing Apple applications.
