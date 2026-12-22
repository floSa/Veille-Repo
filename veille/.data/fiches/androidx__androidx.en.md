# androidx/androidx

> **Jetpack suite** of official libraries for building Android apps compatible across versions.

## The problem
Android platform APIs change with every system version.
Without a decoupled layer, backward compatibility and boilerplate weigh on the developer.

## What it actually does
Gathers the androidx.* packages: Compose, Core, Lifecycle, Navigation, Room, WorkManager, AppCompat.
The libraries are updated independently of the platform.
AAR and JAR binaries are distributed through Google Maven.

## How it is wired
```mermaid
flowchart TD
  V["libraryversions.toml"] --> G["build.gradle"]
  G --> C["core/core/"]
  C --> L["lifecycle/"]
  L --> N["navigation/"]
  CR["compose/runtime/"] --> M["compose/material3/"]
  M --> W["wear/compose/"]
```

## Trying it
No command documented in the README; it points to the onboarding documentation.

## Cost and gotchas
Free. Real requirement: Gradle and the Android ecosystem.
Contributions through GitHub are experimental and limited to a few projects, with a Google contributor agreement.

## What it is not
It is not the Android platform itself.
Not a project to clone in order to use it: you consume the Maven artifacts; no new module is accepted.

## Alternatives
not documented in the README.

## For you
Skip: only useful for developing Android apps, outside the data and MLOps scope.
