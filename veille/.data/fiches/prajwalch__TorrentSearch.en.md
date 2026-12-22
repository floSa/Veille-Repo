# prajwalch/TorrentSearch

> **Android app** that queries several torrent sources at once, for individuals.

## The problem
Searching for a torrent means visiting several sites, often cluttered.

## What it actually does
Parallel search with sorting, filters and results as they arrive.
Opens magnet links, downloads .torrent files and keeps favorites.
Safe mode and connection to a Torznab indexer (Jackett, Prowlarr).

## How it is wired
```mermaid
flowchart TD
  CAT["libs.versions.toml"] --> APPG["app/build.gradle.kts"]
  SET["settings.gradle.kts"] --> APPG
  APPG --> SRC["app/src"]
  SRC --> SCH["app/schemas Room"]
  FL["fastlane/metadata"] --> SRC
  CL["CHANGELOG.md"] --> FL
```

## Trying it
```bash
git clone https://github.com/prajwalch/TorrentSearch.git
cd TorrentSearch
./gradlew assembleDebug
```

## Cost and gotchas
Android 7.1 minimum; JDK 17 and Android SDK to build. Nightly builds may be unstable.

## What it is not
Not a torrent client: you need an external app.
Hosts no files; the legality of the content remains the user's responsibility.

## Alternatives
No alternative named in the README.

## For you
Skip it: a consumer mobile app, with no data or MLOps use.
