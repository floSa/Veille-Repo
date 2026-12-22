# Aidoku/Aidoku

> A free and open-source **manga reader** for iOS, iPadOS and macOS.

## The problem
Reading your local manga and personal servers without ads requires a dedicated app.

## What it actually does
Reads CBZ files, connects to Komga, Kavita and Suwayomi, loads external WASM sources, downloads, tracks reading and offers a dictionary through OCR.

## How it is wired
```mermaid
flowchart TD
  A["Aidoku/App"] --> F["Aidoku/Features"]
  F --> C["Aidoku/Core"]
  E["Aidoku/Extensions"] --> F
  E --> C
  T["ArchiveTests.swift"] --> C
  P["project.pbxproj"] --> A
```

## Trying it
No command documented: TestFlight, AltStore or IPA from the releases.

## Cost and gotchas
Installation outside the App Store to be handled yourself. Nightlies may hinder updates.

## What it is not
Not a content provider. AltStore PAL is not supported.

## Alternatives
No alternative named in the README.

## For you
Skip it: mobile leisure, unrelated to your job.
