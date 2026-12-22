# felangel/bloc

> **State management** following the BLoC pattern, for Dart and Flutter applications.

## The problem
Mixing business logic and interface makes code hard to test and reuse.

## What it actually does
`bloc` separates presentation and logic; `flutter_bloc` and `angular_bloc` integrate it with the interface.
Packages add persistence (`hydrated_bloc`), replay (`replay_bloc`) and event concurrency.
Testing, linting and command-line tools complete the set.
Many examples and IntelliJ and VSCode extensions are provided.

## How it is wired
```mermaid
flowchart TD
  B["bloc"] --> FB["flutter_bloc"]
  B --> BC["bloc_concurrency"]
  BT["bloc_test"] --> B
  FB --> HB["hydrated_bloc"]
  FB --> RB["replay_bloc"]
  BL["bloc_lint"] --> B
```

## Trying it
No command documented in the README: the packages are on pub.dev.

## Cost and gotchas
Free. You need Dart or Flutter.
Some of the cited articles and books target old versions.

## What it is not
Not a UI framework nor a backend.
Of no interest outside the Dart ecosystem, apart from the cited JavaScript port.

## Alternatives
No competing alternative named in the README.

## For you
Ignore it, since Flutter mobile development is not part of data, AI or MLOps work.
