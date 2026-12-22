# SwiftGen/SwiftGen

> **Generator of typed Swift code** from an Apple project's resources.

## The problem
Referring to images, fonts or translations by strings causes runtime crashes.

## What it actually does
Reads asset catalogs, colors, Core Data, fonts, JSON, YAML, plists and localized strings.
Produces constants through customizable Stencil templates.
Driven by a swiftgen.yml file, run at every build.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.swift"] --> CFG["SwiftGenCLI/Config"]
  CFG --> PRS["SwiftGenKit/Parsers"]
  PRS --> CTX["SwiftGenKit/Stencil"]
  CTX --> TPL["templates"]
  TPL --> OUT["Code Swift généré"]
```

## Trying it
```bash
brew install swiftgen
swiftgen config init
swiftgen config run
```

## Cost and gotchas
Free. All teammates must use the same version; the templates mentioned go up to Swift 5.

## What it is not
Not a library embedded at runtime. Nothing outside the Apple ecosystem.

## Alternatives
None named in the README as a replacement.

## For you
Skip: an iOS tool, with no application to data or AI work.
