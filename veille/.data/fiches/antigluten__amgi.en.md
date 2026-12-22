# antigluten/amgi

> **Anki-compatible iOS flashcard client, offline and syncable.**

## The problem
Reviewing your Anki decks on iPhone with a free client and a sync server of your choice.

## What it actually does
SwiftUI interface on top of Anki's official Rust engine, linked by FFI and protobuf: FSRS scheduling, sync, search, templates. Adds an EPUB reader with an offline dictionary, widgets and a Watch application.

## How it is wired
```mermaid
flowchart TD
  UI["AmgiFeatures SwiftUI"] --> CLI["AnkiClients"]
  CLI --> SVC["AnkiServices"]
  SVC --> BACK["AnkiBackend.swift"]
  BACK --> PROTO["AnkiProtoBridge"]
  PROTO --> RUST["anki-bridge-rs lib.rs"]
  RUST --> DB["Collection SQLite"]
```

## Trying it
```bash
git clone --recursive https://github.com/antigluten/amgi.git
cd amgi
./scripts/build-xcframework.sh
./scripts/generate-protos.sh
cd AmgiApp && xcodegen generate && cd ..
open AmgiApp/AmgiApp.xcodeproj
```

## Cost and gotchas
Mac with Xcode 26, Rust stable and nightly, protoc and xcodegen. Licence to be read before any reuse.

## What it is not
It is not the official Anki application, and no ready-to-install distribution is described in the README.

## Alternatives
None named as a client repository in the README.

## For you
Skip, as it is a personal learning tool on iOS; its technical interest, a Swift-Rust bridge, remains outside your stack.
