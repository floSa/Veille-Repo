# IReaderorg/IReader

> **A reader** for web novels and ebooks on Android and desktop, with extensible sources.

## The problem
Online novels are scattered across different sites and hard to read offline.

## What it actually does
Aggregates sources through extensions and JavaScript plugins, including LNReader and Legado import.
Downloads chapters, organizes the library, searches across sources.
Piper text-to-speech on desktop.

## How it is wired
```mermaid
flowchart TD
  AND["android/"] --> PRES["presentation/"]
  DSK["desktop/"] --> PRES
  PRES --> DOM["domain/"]
  DOM --> DATA["data/"]
  DOM --> SAPI["source-api/"]
  SAPI --> PAPI["plugin-api/"]
  DATA --> SUP["supabase/"]
```

## Trying it
No commands in the README: APK and desktop versions are in the GitHub releases.

## Cost and gotchas
Free. Sources must be added manually and the lawfulness of the content depends on them. Android 7.0 minimum.

## What it is not
Not a book provider.
iOS integration is not finished.

## Alternatives
- LNReader: where the source plugins come from.
- Tachiyomi: architectural inspiration, manga-oriented.
- Legado: a Chinese novel reader with importable sources.

## For you
Skip it: it is a leisure app, with nothing for data or AI work.
