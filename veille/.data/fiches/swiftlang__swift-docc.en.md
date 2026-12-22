# swiftlang/swift-docc

> **Documentation compiler** for Swift frameworks and packages, for developers.

## The problem
Producing API documentation and tutorials from Swift code otherwise requires home-made tooling.

## What it actually does
The `docc` command generates and previews documentation from sources and articles.
Integrated in the Swift toolchain on macOS and Linux, and in Xcode.
A separate SwiftPM plugin is used to publish for a package.

## How it is wired
```mermaid
flowchart TD
  CLI["Sources/docc/"] --> CMD["DocCCommandLine"]
  CMD --> CORE["SwiftDocC"]
  CORE --> HTML["DocCHTML"]
  CORE --> COM["DocCCommon"]
  HTML --> COM
```

## Trying it
```bash
docc --help
xcrun docc
```

## Cost and gotchas
Free. You need the Swift toolchain or Xcode.
The `SwiftDocC` library does not guarantee API stability.

## What it is not
It is not a documentation generator for other languages.

## Alternatives
None named as a replacement in the README.

## For you
Skip, since it only documents Swift, a language absent from data or MLOps work.
