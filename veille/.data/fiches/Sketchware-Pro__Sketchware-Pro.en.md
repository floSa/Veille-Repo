# Sketchware-Pro/Sketchware-Pro

> Community **mod** of Sketchware, to create Android applications without writing much code.

## The problem
Sketchware has not been updated for a long time.

## What it actually does
Turns a visual project into a manifest, activity code and XML layouts, then compiles it on the device. Adds features to the original application.

## How it is wired
```mermaid
flowchart TD
  A["app/src"] --> PB["a.a.a.ProjectBuilder"]
  PB --> J["a.a.a.Jx activités"]
  PB --> O["a.a.a.Ox layouts"]
  PB --> I["a.a.a.Ix manifeste"]
  L["app/libs sketch-classes.jar"] --> A
  G["build.gradle"] --> A
```

## Trying it
No command documented: compile with Gradle, preferably in Android Studio.

## Cost and gotchas
Mod of a third-party application: legally fragile status according to its own authors, and publishing to a store is forbidden.

## What it is not
Not official software, and the repo only contains numerous classes, with part of it as a precompiled library.

## Alternatives
not documented

## For you
Skip: uncertain rights and no link with data or MLOps.
