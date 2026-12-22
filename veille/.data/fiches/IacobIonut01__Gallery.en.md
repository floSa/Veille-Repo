# IacobIonut01/Gallery

> **A free Android photo and video gallery** in Jetpack Compose, published under the name ReFra.

## The problem
Preinstalled galleries are often closed, tied to a cloud or short on features.

## What it actually does
Media management with trash, location map and cloud providers such as Immich or ownCloud.
An `offline` variant removes all online features.
Image and video editor with native code; one module contains AI models.

## How it is wired
```mermaid
flowchart TD
  feat["app/feature"] --> core["app/core"]
  feat --> ml["app/ml-models"]
  feat --> eui["editor/ui"]
  eui --> ecore["editor/core"]
  eui --> render["editor/render"]
  render --> nat["editor/native"]
  eui --> vid["editor/video-codec"]
```

## Trying it
```bash
# Aucune commande documentée : installer via F-Droid, Google Play,
# GitHub Releases ou Obtainium.
```

## Cost and gotchas
Free (Apache-2.0); the Google Play version is paid, as a way of supporting.
Android 11 minimum; network and location permissions outside the `offline` variant.

## What it is not
Not a backup service.
The AI models are not documented in the README.

## Alternatives
No alternative named in the README.

## For you
Skip it for work; the embedded models module is only worth a look if you do inference on mobile.
