# apple/swift-argument-parser

> Official Swift library for declaring typed command-line interfaces.

## The problem
Parsing arguments by hand produces poor error messages and help that is never up to date.

## What it actually does
You annotate a type's properties with `@Argument`, `@Option` or `@Flag`. The library splits the command line, fills the type and calls `run()`. It generates help, usage messages and shell completions. Subcommands and async are supported.

## How it is wired
```mermaid
flowchart TD
  P["Argument, Option, Flag"] --> PA["ParsableArguments.swift"]
  PA --> PC["ParsableCommand.swift"]
  PC --> CP["CommandParser.swift"]
  CP --> SA["SplitArguments.swift"]
  PC --> HG["HelpGenerator.swift"]
```

## Trying it
No install command; SwiftPM dependency:
```swift
.package(url: "https://github.com/apple/swift-argument-parser", from: "1.7.0")
```

## Cost and gotchas
Free. A minor version may require a newer Swift toolchain.

## What it is not
It is not a terminal UI framework. The exact help text is not a stable API.

## Alternatives
None named in the README.

## For you
Skip unless you write tools in Swift, which is rare in data and MLOps.
