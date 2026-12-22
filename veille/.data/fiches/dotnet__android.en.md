# dotnet/android

> **.NET bindings** for the Android SDK and tooling, to develop Android applications in C#.

## The problem
The Android SDK targets Java and Kotlin.
A .NET team needs bindings and a build chain to target Android without switching languages.

## What it actually does
Provides the open source C# bindings for the Android SDK and the build tooling.
Ships as an optional workload for .NET 6 and later, updated independently.
Part of .NET MAUI and can also be used on its own for native Android development.

## How it is wired
```mermaid
flowchart TD
  JI["external/Java.Interop"] --> GEN["src/generator"]
  GEN --> MONO["src/Mono.Android"]
  TASKS["src/Xamarin.Android.Build.Tasks"] --> MSTASKS["src/Microsoft.Android.Build.Tasks"]
  TPL["src/Microsoft.Android.Templates"] --> MONO
  GT["tests/generator-Tests"] --> GEN
  MT["tests/Mono.Android-Tests"] --> MONO
```

## Trying it
```bash
dotnet workload install android
```

## Cost and gotchas
Free. Requires the .NET 6 SDK or later.
The old classic Xamarin.Android installers are no longer supported.

## What it is not
It is not a cross-platform UI framework: that role belongs to .NET MAUI.
This repository is only about Android.

## Alternatives
None named in the README.

## For you
Skip it: only useful if you develop Android applications in C#, which falls outside data or MLOps work.
