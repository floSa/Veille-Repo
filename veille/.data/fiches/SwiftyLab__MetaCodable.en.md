# SwiftyLab/MetaCodable

> **Swift macros that generate custom `Codable` implementations.**

## The problem
Renamed keys, nested JSON or missing values force you to write a lot of boilerplate.

## What it actually does
`@Codable` with `@CodedAt`, `@CodedIn` and `@Default` generates encoding and decoding.
Handles enums tagged in various ways or untagged.
Provides helper coders for dates, base64 and lenient sequences.

## How it is wired
```mermaid
flowchart TD
  COD["Codable.swift"] --> MP["MacroPlugin/Plugin.swift"]
  CAT["CodedAt.swift"] --> MP
  MP --> PCX["AttributeExpander.swift"]
  PCX --> VAR["EnumVariable.swift"]
  HC["HelperCoder.swift"] --> HCD["DateCoder.swift"]
  BP["MetaProtocolCodable"] --> PG["ProtocolGen/Generate.swift"]
```

## Trying it
No documented command. Dependency to add to `Package.swift`:
```bash
# .package(url: "https://github.com/SwiftyLab/MetaCodable.git", from: "1.0.0")
```

## Cost and gotchas
Free, Swift 5.9 minimum (5.9.1 on Windows). The macro has limitations documented separately.

## What it is not
It is not a format or a schema validator. It only serves Swift code.

## Alternatives
No alternative named in the README, apart from Swift's standard `Codable`.

## For you
Skip, because it is Swift application code, outside the usual data stack.
