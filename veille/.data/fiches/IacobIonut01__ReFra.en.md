# IacobIonut01/ReFra

> **A free Android gallery** in Jetpack Compose, formerly named Gallery.

## The problem
Browsing and editing your media without depending on a proprietary app.

## What it actually does
Screens in `app/feature`, common base in `app/core` and `app/commonApp`.
The `editor` module processes images and videos down to native code.
`scripts/native` builds the HEIF and codec libraries.
An `offline` variant without network.

## How it is wired
```mermaid
flowchart TD
  feat["app/feature"] --> core["app/core"]
  feat --> common["app/commonApp"]
  feat --> eui["editor/ui"]
  eui --> render["editor/render"]
  render --> nat["editor/native"]
  scr["scripts/native"] --> nat
```

## Trying it
```bash
# Aucune commande documentée : installer via F-Droid, Google Play,
# GitHub Releases ou Obtainium.
```

## Cost and gotchas
Free (Apache-2.0), paid Play Store version. Android 11 minimum.
Check the published signing fingerprint for a manually downloaded APK.

## What it is not
Not a project distinct from Gallery: same tree, new name.

## Alternatives
No alternative named in the README.

## For you
Skip it: a duplicate of Gallery and a consumer app unrelated to data.
