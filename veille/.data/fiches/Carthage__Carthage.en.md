# Carthage/Carthage

> **Decentralized dependency manager** for Xcode projects, which builds binary frameworks.

## The problem
Integrating third-party libraries into Xcode by hand is laborious.
A centralized manager modifies the project for you.

## What it actually does
Reads a `Cartfile`, resolves versions, fetches sources through Git and builds with `xcodebuild`.
Produces XCFrameworks that you add to the project yourself; `Cartfile.resolved` pins the versions.
Can download prebuilt binaries.

## How it is wired
```mermaid
flowchart TD
  MN["main.swift"] --> UP["Update.swift"]
  UP --> PR["Project.swift"]
  PR --> CF["Cartfile.swift"]
  PR --> RS["Resolver.swift"]
  PR --> GT["Git.swift"]
  PR --> XC["Xcode.swift"]
```

## Trying it
```bash
brew install carthage
carthage update --use-xcframeworks
carthage bootstrap
```

## Cost and gotchas
Requires macOS and Xcode. Only frameworks are handled, not classic static libraries; integration remains manual.

## What it is not
No central package registry: discovery is harder.
It is not a cross-platform tool.

## Alternatives
CocoaPods: more automated, creates the Xcode workspace for you.

## For you
Skip it: reserved for Apple development, with no data or MLOps use.
