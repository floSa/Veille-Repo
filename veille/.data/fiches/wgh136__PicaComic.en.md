# wgh136/PicaComic

> **Multi-source Flutter comic reader, obsolete and replaced by venera.**

## The problem
Comics spread across several sites force you to switch applications.
Favourites and history do not follow.

## What it actually does
Browses and reads online from five announced sources, plus custom sources.
Downloads, manages favourites and history, synchronises over WebDAV.
Several built-in sources target adult content.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> EXP["explore_page.dart"]
  EXP --> CS["comic_source.dart"]
  CS --> PICA["picacg.dart"]
  PICA --> NET["methods.dart"]
  EXP --> RD["comic_reading_page.dart"]
  RD --> DL["download.dart"]
```

## Trying it
```bash
git clone https://github.com/wgh136/PicaComic
```

## Cost and gotchas
Flutter to install for building.
Content from third-party sources with uncertain rights.

## What it is not
Not a maintained project.
Not an official client of the targeted sites.

## Alternatives
- venera: the successor named by the author.

## For you
Skip: archived, leisure, with no value for data or MLOps.
