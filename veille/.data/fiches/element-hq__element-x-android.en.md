# element-hq/element-x-android

> Element's next-generation **Android Matrix client**, rewritten on the Matrix Rust SDK.

## The problem
The old Element client had to be replaced by a more recent, shared foundation.

## What it actually does
Jetpack Compose UI, Appyx navigation, Android 7 and later.
The features (messages, login, verification, settings) rely on `libraries/matrix`.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> N["appnav"]
  N --> M["features/messages"]
  N --> L["features/login"]
  M --> X["libraries/matrix"]
  L --> X
  P["libraries/push"] --> X
```

## Trying it
No command documented: clone, open in Android Studio and choose the `app` configuration.

## Cost and gotchas
You need an account on a Matrix server.
AGPL-3.0; the Rust FFI is announced as experimental.

## What it is not
It is not a Matrix server.

## Alternatives
Element Classic, the old client that the README advises new users against.

## For you
Skip it unless your team uses Matrix: a messaging client, outside data and AI.
