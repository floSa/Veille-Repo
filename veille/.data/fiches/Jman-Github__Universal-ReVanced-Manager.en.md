# Jman-Github/Universal-ReVanced-Manager

> **Android manager** for applying ReVanced, Morphe and Reseam patch bundles to apps.

## The problem
Each patch ecosystem has its own formats and execution engine.
Repatching several apps after each update is done by hand.

## What it actually does
Loads `.rvp`, `.mpp` and `.reseam` bundles, local or remote, and applies them to APKs or split archives.
Manages patch profiles, batch patching, automatic repatching, signing and several installation methods, with or without root.
Includes standalone tools: merging split APKs, signing, creating and converting keystores.
No patch bundle is installed at the start.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> API["api/src"]
  APP --> DB["app/schemas"]
  API --> MRG["shared/merger"]
  MRG --> APE["libs/APKEditor-1.4.7.jar"]
  BS["buildSrc/"] --> APP
  VER["gradle/libs.versions.toml"] --> APP
```

## Trying it
No documented command. The README points to downloading the APK from the GitHub Releases.

## Cost and gotchas
Free. Patching consumes memory; ReVanced v21 and v22 bundles require separate execution plugins.
The signing key is not included in the JSON backup: export it separately.

## What it is not
Not a patch provider: it loads them from third-party sources, whose reliability remains to be checked.
Modifying third-party apps may breach their terms of use.
A re-signed app may lose services tied to its original signature.

## Alternatives
None presented as an alternative in the README; the project derives from ReVanced Manager.

## For you
Skip: a tool for modifying Android apps, of no use in a data, AI or MLOps workflow.
