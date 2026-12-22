# parallelcc/MiCTS

> **Android application** that triggers Google's Circle to Search on Android 9 to 16.

## The problem
Some devices do not offer a way to trigger Circle to Search.

## What it actually does
Opening the app or tapping a tile launches the search. With root and LSPosed, a module adds triggers (gesture bar, Home) and makes the device pass as another model to Google.

## How it is wired
```mermaid
flowchart TD
  V["libs.versions.toml"] --> A["app/build.gradle.kts"]
  A --> S["app/src"]
  A --> P["proguard-rules.pro"]
  C["crowdin.yml"] --> S
  S --> G["application Google"]
```

## Trying it
No documented command; the README describes installing the APK and the settings.

## Cost and gotchas
Free. Up-to-date Google app set as default assistant required; advanced options need root and LSPosed.

## What it is not
It is not a reimplementation of the feature: it only triggers it and does not fix its problems.

## Alternatives
Not documented: no alternative named.

## For you
Skip, as it is a phone usage tweak unrelated to data.
