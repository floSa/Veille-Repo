# osmandapp/OsmAnd

> **Mobile application** for offline maps and navigation based on OpenStreetMap data.

## The problem
Online navigation costs data and stops without a network.
Proprietary maps cannot be corrected by yourself.

## What it actually does
Displays vector maps stored on the device and computes car, bike and pedestrian routes, with voice guidance.
Address and point-of-interest search, GPX tracks, contribution to OSM.
Extensions through plugins and an API.

## How it is wired
```mermaid
flowchart TD
  OSA["OsmAnd/src"] --> JAV["OsmAnd-java/src"]
  OSA --> SHA["OsmAnd-shared/src"]
  TEL["OsmAnd-telegram"] --> API["OsmAnd-api"]
  API --> OSA
  PLG["plugins/Osmand-Nautical"] --> OSA
```

## Trying it
No documented command; the application is installed from the stores, and building is described on the website.

## Cost and gotchas
Free version limited to 16 map files and without Wikipedia; OsmAnd+ and Pro are paid.
Licence not identified by GitHub: check it before reuse.

## What it is not
It is not a map server or a ready-to-integrate routing SDK.
Quality depends on local OpenStreetMap coverage.

## Alternatives
not documented in the README.

## For you
Skip for work: a good consumer application, but nothing to plug into a data pipeline.
