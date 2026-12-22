# Predidit/KazumiRules

> **Repository of JSON rules** that tell the Kazumi application where to look for anime videos.

## The problem
Each anime site has its own search and playback structure.
The application needs an up-to-date description of each one.

## What it actually does
One JSON file per site describes the search (GET or POST) and the player parsing.
`script/update_index.dart` regenerates `index.json` and the version table in the README.
`check_deprecated_rules.dart` spots obsolete rules.
Some rules filter ads out of HLS streams.

## How it is wired
```mermaid
flowchart TD
  R["AGE.json et autres règles"] --> U["script/update_index.dart"]
  C["script/check_deprecated_rules.dart"] --> R
  U --> I["index.json"]
  U --> M["README.md"]
  I --> K["Application Kazumi"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Rules break when a site changes.
The legality of the content served by these sites is not documented; assess it yourself.

## What it is not
It is neither a video player nor a content host.
Without Kazumi, these files are of little use.

## Alternatives
None named in the README.

## For you
Skip: these are scraping selectors for entertainment, of no value for data or AI work.
