# android/snippets

> **Code snippets** from the official Android documentation, for app developers.

## The problem
Snippets frozen in HTML lack context and may stop compiling.
The reader cannot see how to integrate them.

## What it actually does
Gradle modules by theme gather the snippets from developer.android.com, checked in continuous integration.
A WebAssembly launcher and a screenshot generator produce the Compose previews.
Migration from HTML is still under way.

## How it is wired
```mermaid
flowchart TD
  G["settings.gradle.kts"] --> C["compose/snippets"]
  G --> V["views/src"]
  G --> R["room/src"]
  W["preview/wasm"] --> C
  GEN["preview/generator"] --> C
  K["kmp/shared"] --> C
```

## Trying it
No command in the README: local compilation is described in `preview/README.md`.

## Cost and gotchas
Free. You need the Android development environment to run the snippets.

## What it is not
Not a complete app nor a project template.

## Alternatives
None cited in the README.

## For you
Skip unless you develop for Android, since it covers neither data nor MLOps.
