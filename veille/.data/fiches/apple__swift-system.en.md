# apple/swift-system

> **Swift library** of typed interfaces to system calls, for low-level developers.

## The problem
Calling the system's C APIs from Swift exposes types that are unsafe and not very expressive.

## What it actually does
It provides types such as `FilePath` and `FileDescriptor` to open, write and close files.
Each platform exposes its own APIs, with no cross-platform abstraction.
Source stability is guaranteed on Darwin and POSIX, not on Windows. SwiftNIO and SwiftPM are the intended targets.

## How it is wired
```mermaid
flowchart TD
  pkg["Package.swift"] --> sys["Sources/System"]
  sys --> csys["Sources/CSystem shims.c"]
  sys --> stat["Sources/CSystemStatFS"]
  tests["Tests/SystemTests"] --> sys
  prop["Proposals/"] --> sys
```

## Trying it
No documented shell command: add `.package(url: "https://github.com/apple/swift-system", from: "1.8.0")` to `Package.swift`.

## Cost and gotchas
Free. Versions 1.7 and 1.8 require Swift 6.1 (Xcode 16.3).
A minor version may raise the minimum toolchain version.

## What it is not
It is not a portability layer: the `#if os()` checks remain necessary.
Declarations prefixed with an underscore are not part of the public API.

## Alternatives
No alternative named in the README.

## For you
Of no interest unless you write systems Swift, which falls outside the data and MLOps scope.
