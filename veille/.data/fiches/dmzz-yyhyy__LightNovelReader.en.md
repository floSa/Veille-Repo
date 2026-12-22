# dmzz-yyhyy/LightNovelReader

> Android app for reading light novels, with interchangeable data sources.

## The problem
Reading and following novels from several sources offline on mobile is scattered.

## What it actually does
Kotlin and Jetpack Compose app: offline cache, browsing, shelves, EPUB export.
Plugins add data sources, including manga.
Android 7.0 to 15.

## How it is wired
```mermaid
flowchart TD
  A["app/"] --> API["api/"]
  A --> EP["epub/"]
  A --> K["ktor-browser/"]
  PL["plugin/js"] --> API
  PR["proxy/"] --> API
  B["benchmark/"] --> A
```

## Trying it
No usage command: download from GitHub Releases or F-Droid.

## Cost and gotchas
Free. The content depends on third-party sources, whose legality is not addressed.

## What it is not
Not a library of books: a reader.

## Alternatives
None named in the README.

## For you
Skip it: mobile leisure, unrelated to data.
