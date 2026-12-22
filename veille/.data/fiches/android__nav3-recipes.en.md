# android/nav3-recipes

> **Code recipes** for the Jetpack Navigation 3 library, for Android developers.

## The problem
A new navigation library is hard to learn without isolated examples per use case.

## What it actually does
Each recipe shows a single concept in its own `Activity`: back stacks, deep links, scenes, animations, ViewModel, modularisation.
The `main` branch tracks the latest Nav3 version, sometimes alpha; stable versions are in the releases.

## How it is wired
```mermaid
flowchart TD
  pick["RecipePickerActivity.kt"] -.-> basic["basic"]
  pick -.-> deep["deeplink"]
  pick -.-> scenes["scenes"]
  pick -.-> stacks["multiplestacks"]
  pick -.-> mod["modular"]
```

## Trying it
No command documented: clone the repository and open it in Android Studio.

## Cost and gotchas
Free; Android Studio required. Code on `main` may break with alpha versions.

## What it is not
It is not the navigation library itself, nor an app to ship.

## Alternatives
- Compose Multiplatform recipes: the multiplatform variant.

## For you
Skip: useful only for Android development with Compose.
