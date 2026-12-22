# battlecatsultimate/BCU_Android

> **Android version** of Battle Cats Ultimate, for Battle Cats players.

## The problem
Not documented in the README.

## What it actually does
Android project with a single `app` module, a Battle Cats Ultimate player judging from the code.
Git submodules bring in external components.

## How it is wired
```mermaid
flowchart TD
  A["settings.gradle"] --> B["app/build.gradle"]
  C["build.gradle"] --> B
  D[".gitmodules"] --> E["app/src"]
  B --> E
  F["proguard-rules.pro"] --> E
```

## Trying it
No command documented.

## Cost and gotchas
Java and Android SDK required. No license, and the game content has its own rights (not documented).

## What it is not
It is not the official game.

## Alternatives
None named in the README.

## For you
Skip, as it is a tool around a game, with no documentation and stopped since 2024.
