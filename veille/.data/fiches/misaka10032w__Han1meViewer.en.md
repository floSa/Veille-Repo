# misaka10032w/Han1meViewer

> **Unofficial Android client** for browsing an adults-only video site.

## The problem
The targeted site has no comfortable mobile client with downloading and lists.

## What it actually does
Jetpack Compose interface, pages parsed with Jsoup, playback, search, background downloads, local history, application lock and backup.

## How it is wired
```mermaid
flowchart TD
  S["écrans Compose"] --> N["NetworkRepo.kt"]
  N --> H["HanimeNetwork.kt"]
  H --> P["Parser.kt"]
  S --> D["DatabaseRepo.kt"]
  W["worker de téléchargement"] --> F["HFileManager.kt"]
```

## Trying it
```bash
git clone https://github.com/misaka10032w/Han1meViewer.git
./gradlew :app:assembleDebug
```

## Cost and gotchas
Adults only. It integrates Firebase (analytics and crash reports), and the content remains the property of its authors.
The author forbids any advertising of the project.

## What it is not
It is neither an official service nor affiliated with the site.
It breaks if the site changes its HTML structure.

## Alternatives
- YenalyLiew/Han1meViewer: the original project, of which this one is a fork.

## For you
Ignore, because it is an adult content client with no data or AI benefit.
