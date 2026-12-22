# fzyzcjy/flutter_rust_bridge

> **Binding generator** between Dart/Flutter and Rust, for cross-platform application developers.

## The problem
Calling Rust from Flutter means hand-writing repetitive binding code prone to memory errors.

## What it actually does
You write normal Rust, `flutter_rust_bridge_codegen` generates the Dart and Rust glue.
Arbitrary types, async and sync, calls from Rust to Dart, `Stream` and `Result` translated.
Targets: Android, iOS, Windows, Linux, macOS and Web. Parsing of third-party crates remains experimental.

## How it is wired
```mermaid
flowchart TD
  gen["frb_codegen/src"] --> rt["frb_rust/src"]
  gen --> dart["frb_dart/lib"]
  mac["frb_macros/src"] --> rt
  rt --> ex["frb_example/pure_dart"]
  dart --> ex
  tools["tools/frb_internal"] --> ex
```

## Trying it
```bash
cargo install flutter_rust_bridge_codegen && flutter_rust_bridge_codegen create my_app && cd my_app && flutter run
flutter_rust_bridge_codegen generate && flutter run
```

## Cost and gotchas
Free, MIT license. The Rust and Flutter toolchains must be installed.

## What it is not
It is not a UI framework: Flutter does the interface, the bridge only does the binding.
Some features (lifetimes, third-party crates) are announced as experimental.

## Alternatives
None named in the README.

## For you
Skip it unless you need to embed a Rust computation in a mobile application, which is outside everyday data and MLOps work.
