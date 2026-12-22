# LagradOst/QuickNovel

> Ad-free Android **application** for downloading novels and reading them as EPUB.

## The problem
Reading novels published on many sites means adverts and scattered browsing.

## What it actually does
Queries dozens of third-party novel sites, aggregates the results, downloads the texts and also serves as an EPUB reader.

## How it is wired
```mermaid
flowchart TD
  BG["build.gradle.kts"] --> LV["gradle/libs.versions.toml"]
  BG --> AB["app/build.gradle"]
  AB --> AS["app/src"]
  AB --> PG["proguard-rules.pro"]
  AS --> SITES["sites de romans tiers"]
```

## Trying it
No documented command: install the APK from the Releases page.

## Cost and gotchas
Free. The legality of the content depends on the sources, and the app leaves that responsibility to the user.

## What it is not
Hosts no content and does not guarantee the sites' availability. Scraping breaks when a site changes.

## Alternatives
not documented

## For you
Skip: leisure reading, with sources of doubtful legal status, no data use.
