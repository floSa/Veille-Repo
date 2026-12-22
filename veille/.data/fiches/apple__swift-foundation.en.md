# apple/swift-foundation

> **Shared implementation** of Swift's base types, for all platforms.

## The problem
Without a common base, dates, data, URLs and JSON behave differently depending on the platform.

## What it actually does
Provides `FoundationEssentials` and `FoundationInternationalization`: `URL`, `Data`, `JSONDecoder`, `Locale`, `Calendar`.
Built into the system on Apple platforms and into Swift toolchains elsewhere.
Relies on a dedicated ICU library and on swift-collections.

## How it is wired
```mermaid
flowchart TD
  C["_FoundationCShims"] --> E["FoundationEssentials"]
  MA["FoundationMacros"] --> E
  E --> I["FoundationInternationalization"]
  D["données ICU"] --> I
  P["Package.swift"] --> E
  T["Tests/"] --> E
```

## Trying it
No command in the README. Use `import FoundationEssentials` with the installed toolchain.

## Cost and gotchas
Building requires a Swift nightly toolchain matching the branch.

## What it is not
It is not a dependency to add to your project: the README rules that out, prefer the provided version.

## Alternatives
- swift-corelibs-foundation: compatibility with the old APIs outside Apple platforms.

## For you
Skip, since it is an internal building block of the Swift ecosystem, far from your stack.
