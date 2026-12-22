# deretame/Breeze

> **Cross-platform comic reader with plugins, for mobile and desktop readers.**

## The problem
Reading comics from multiple sources means one app or site per source.
Habits and library stay scattered across devices.

## What it actually does
Flutter app with reading screens and a library, for Android, iOS, Windows, macOS and Linux.
A Rust core runs the source plugins with rquickjs and manages LMDB storage.
WebDAV backups are provided on the network side, and image super-resolution on iOS and macOS.
Plugins are announced as beta.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> page["lib/page"]
  page --> service["lib/service"]
  service --> net["lib/network - webdav.dart"]
  service --> rsrc["rust/src - lib.rs"]
  rsrc --> qjs["rust/rquickjs_playground"]
  rsrc --> lmdb["rust/lmdb_vl32"]
```

## Trying it
```bash
brew tap deretame/breeze
brew install --cask breeze
```

## Cost and gotchas
Free; on macOS the app is not signed and requires `xattr -cr`.
Building requires Flutter, Rust, LLVM, a JDK and the Android NDK.

## What it is not
It is not a content service: the sources come from plugins, several of them adult.
The plugin API may change; the README advises against developing on it.

## Alternatives
No alternative named in the README.

## For you
Skip it for a data / AI profile: it is a leisure reader, and only the Flutter-Rust bridge with an embedded JS engine is worth a technical look.
