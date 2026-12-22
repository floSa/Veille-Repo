# googlesamples/unity-jar-resolver

> **Unity plugin that resolves native dependencies** for Android and iOS, now archived by Google.

## The problem
Unity plugins that require native libraries in different versions conflict at build time.

## What it actually does
Reads XML dependency files, downloads Android libraries via Gradle, handles CocoaPods and Swift packages on iOS, adds registries to the Package Manager and cleans up old plugin versions.

## How it is wired
```mermaid
flowchart TD
  VH["VersionHandler.cs"] --> VI["VersionHandlerImpl.cs"]
  VI --> X["XmlUtilities.cs"]
  X --> G["GradleResolver.cs"]
  X --> IO["IOSResolver.cs"]
  G --> DEP["Dependency.cs"]
  PM["PackageManagerResolver.cs"] --> VI
```

## Trying it
```shell
openupm add com.google.external-dependency-manager
```

## Cost and gotchas
Free. Archived: no more fixes. Usage reporting can be enabled in the settings. Copies bundled in other plugins create conflicts.

## What it is not
Not the advised route: Google points to Unity's official package, available from Unity 2022.3 with the same XML format.

## Alternatives
- Unity's External Dependency Manager: the official successor recommended by the README.

## For you
Skip: a mobile game development tool, archived.
