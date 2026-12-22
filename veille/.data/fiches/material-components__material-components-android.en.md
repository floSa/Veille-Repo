# material-components/material-components-android

> **Material Design components** for Android views, now in maintenance mode.

## The problem
Reproducing Material Design by hand on Android views is slow and inconsistent.

## What it actually does
Provides the component library in `lib/java`, built with Gradle.
A catalog application shows each component, with tests and theming documentation.

## How it is wired
```mermaid
flowchart TD
  GR["build.gradle"] --> LIB["lib/java"]
  LIB --> CAT["catalog/java"]
  TST["testing/java"] --> JT["lib/javatests"]
  TS["tests/javatests"] --> LIB
  DOC["docs/components"] --> LIB
```

## Trying it
No command documented in the README; it refers to the getting started guide.

## Cost and gotchas
Free, Apache-2.0. No new features planned: migrate to Jetpack Compose.

## What it is not
Not the Compose library.
Not a choice for a new application.

## Alternatives
Compose Material 3 is recommended by the README; no repository is named.

## For you
Skip it, since it is Android development, and in maintenance; unrelated to data or AI.
