# pointfreeco/swift-tagged

> Swift **wrapper type** that distinguishes at compile time between values of the same raw type.

## The problem
Two `Int` identifiers are interchangeable to the compiler. You can load the wrong user's subscription without an error.

## What it actually does
`Tagged<Tag, Raw>` creates distinct types from a base type.
Equality, hashing, comparison, encoding, literals and arithmetic follow the raw type.
Two optional modules cover time (seconds, milliseconds) and money (dollars, cents).

## How it is wired
```mermaid
flowchart TD
  P["Package.swift"] --> T["Tagged.swift"]
  T --> U["UUID.swift"]
  T --> M["TaggedMoney.swift"]
  T --> TI["TaggedTime.swift"]
  TT["TaggedTests.swift"] --> T
  MT["TaggedMoneyTests.swift"] --> M
```

## Trying it
Add the dependency in `Package.swift`; no documented command:
```bash
# .package(url: "https://github.com/pointfreeco/swift-tagged", from: "0.6.0")
```

## Cost and gotchas
Free; actual requirement: Swift and SwiftPM. Distinct tags must be declared for two strings in the same container.

## What it is not
Not content validation: an `Email` can contain any string. `TaggedMoney` does not handle currencies.

## Alternatives
No alternative repository; the README only compares with `typealias` and `RawRepresentable`.

## For you
Off topic unless you develop in Swift; the idea of tagged types exists in Python with typing tools, worth keeping as a principle.
