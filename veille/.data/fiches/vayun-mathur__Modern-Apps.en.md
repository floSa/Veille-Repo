# vayun-mathur/Modern-Apps

> **Suite of libre Android applications** to replace the Google or Apple ecosystem day to day.

## The problem
A phone's basic applications often come from proprietary ecosystems.
The libre replacements are scattered and uneven in appearance.

## What it actually does
A single repository gathers Kotlin Jetpack Compose applications: calendar, photos, files, YouPipe, location sharing, games.
Several are still in progress or announced, including Maps and Communicate.
The shared libraries cover the interface, maps and local models, and an MA store distributes them.

## How it is wired
```mermaid
flowchart TD
  gradle["build.gradle.kts et Cargo.toml"] --> lib["library/ui"]
  lib --> maps["maps/src"]
  lib --> photos["photos/src"]
  libmap["library/map"] --> maps
  libml["library/ml"] --> photos
  appstore["appstore/src"] --> maps
  youpipe["youpipe/extractor"] --> appstore
```

## Trying it
No command. The README recommends the MA App Store, or the F-Droid repository `https://maproj.org/fdroid`.

## Cost and gotchas
Free, Android 12 and 64-bit in general. Check the certificate fingerprint published in the README.
Some system applications only work under MAOS.

## What it is not
It is neither an operating system nor a closed ecosystem.
The list includes applications not yet available.

## Alternatives
None named as a replacement; Material-Suite is the author's former project.

## For you
Skip for work, since it is a personal phone choice and not a data or MLOps tool.
