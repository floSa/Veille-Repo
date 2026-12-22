# coil-kt/coil

> **Image loading** in Kotlin for Android and Compose Multiplatform.

## The problem
Downloading, caching and resizing images by hand causes slowness and excessive memory use.

## What it actually does
`AsyncImage` loads an image by URL, with memory and disk caches, downsampling and cancellation.
Networking is a module of your choice (OkHttp, Ktor, HttpEngine).
Separate modules decode GIF, SVG and video.

## How it is wired
```mermaid
flowchart TD
  CP["coil-compose-core"] --> CC["coil-core"]
  NC["coil-network-core"] --> CC
  NO["coil-network-okhttp"] --> NC
  NK["coil-network-ktor3"] --> NC
  SV["coil-svg"] --> CC
  GF["coil-gif"] --> CC
```

## Trying it
No shell command documented: add `io.coil-kt.coil3:coil-compose:3.6.3` and a network module to the Gradle dependencies.

## Cost and gotchas
Free. Without a network module, URLs do not load.

## What it is not
Not an image processing or vision library.

## Alternatives
No alternative named in the README.

## For you
Skip, unless you write an Android application, which is not data or MLOps work.
