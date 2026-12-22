# auth0/SimpleKeychain

> **Swift wrapper** around the Apple keychain to store secrets by key.

## The problem
The native Keychain API is verbose and error-prone for keeping a token.

## What it actually does
Saves, reads, lists and deletes strings or data, with accessibility levels and typed errors. Distributed through Swift Package Manager, CocoaPods and Carthage.

## How it is wired
```mermaid
flowchart TD
  PS["Package.swift"] --> SK["SimpleKeychain.swift"]
  PD["SimpleKeychain.podspec"] --> SK
  SK --> AC["Accessibility.swift"]
  SK --> ER["SimpleKeychainError.swift"]
  TS["SimpleKeychainSpec.swift"] --> SK
```

## Trying it
```bash
pod install
carthage bootstrap --use-xcframeworks
```

## Cost and gotchas
Free. Requires Xcode 26, Swift 6 and at least iOS 16 or macOS 13; old versions are dropped in minor releases.

## What it is not
It is not an Auth0 authentication service, nor a solution outside the Apple ecosystem.

## Alternatives
None cited in the README.

## For you
Skip unless you develop Apple applications: nothing to take from it for data.
