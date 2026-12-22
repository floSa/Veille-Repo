# vivy-company/vvterm

> **An SSH terminal for iOS and macOS with server synchronization.**

## The problem
Administering servers from an iPhone or a Mac requires a proper terminal and synchronized credentials.

## What it actually does
Rendering by Ghostty, transport by libssh2 and OpenSSL, CloudKit sync and credentials stored locally in the Keychain. A Live Activity is planned as a target. Code organized into domain, application, infrastructure and interface.

## How it is wired
```mermaid
flowchart TD
  IOS["VVTerm-iOS"] --> A["VVTermApp.swift"]
  MAC["VVTerm-macOS"] --> A
  A --> CV["ContentView.swift"]
  CV --> FT["VVTerm/Features"]
  FT --> CR["VVTerm/Core"]
  LA["VVTermLiveActivity"] --> SH["VVTermShared"]
  BS["scripts/build.sh"] --> CR
```

## Trying it
```bash
brew install zig cmake
git clone https://github.com/vivy-company/vvterm.git
cd vvterm
./scripts/build.sh all
open VVTerm.xcodeproj
```

## Cost and gotchas
Building is limited to Apple Silicon Macs with Xcode 16, Zig and CMake. The GPL license and a contributor agreement apply.

## What it is not
It is not a Linux or Windows terminal. The README documents neither pricing nor a binary distribution channel.

## Alternatives
None cited in the README.

## For you
Worth watching if you drive training machines from an iPhone or a Mac; otherwise of no interest.
