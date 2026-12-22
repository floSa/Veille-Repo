# Suwayomi/Suwayomi-Server

> **Manga reading server that runs extensions built for Mihon.**

## The problem
Mihon extensions only run on Android: library and progress stay tied to one device.

## What it actually does
Installs and runs these extensions, manages library, updates, downloads, backups, MyAnimeList or AniList tracking and OPDS. Several web, desktop and mobile clients connect to it; FlareSolverr is supported.

## How it is wired
```mermaid
flowchart TD
  web["WebUI ou VUI"] --> http["Javalin"]
  http --> gql["GraphQL"]
  gql --> logic["Services"]
  logic --> db["DBManager.kt"]
  logic --> compat["AndroidCompat"]
  logic --> net["network"]
```

## Trying it
```bash
java -jar Suwayomi-Server-vX.Y.Z-rxxxx.jar
```

## Cost and gotchas
Java 21 for the jar; packages and a Docker image are available. Some Debian and Ubuntu packages are abandoned. MPL-2.0 license. Access at http://localhost:4567.

## What it is not
Not a content provider nor a Mihon fork. The legality of sources depends on the extensions chosen.

## Alternatives
No alternative server named in the README.

## For you
Skip it: a leisure service, unrelated to data or MLOps.
