# organicmaps/organicmaps

> **Offline maps and GPS** without tracking, for hikers, cyclists and drivers.

## The problem
The dominant map applications require a network and collect your movements.

## What it actually does
You download OpenStreetMap regions, then search and compute routes without a connection.
Navigation guides you on foot, by bike and by car, with contour lines and public transport.
Bookmarks and tracks are imported and exported as KML, KMZ, GPX or GeoJSON.

## How it is wired
```mermaid
flowchart TD
  APP["MwmActivity.java"] --> FW["Framework.java"]
  APP --> SJ["SearchEngine.java"]
  SJ --> SC["libs/search/engine.cpp"]
  SC --> MD["libs/storage/storage.cpp"]
  FW --> RT["directions_engine.cpp"]
  RT --> MD
```

## Trying it
No documented command: install from the app stores or the betas.

## Cost and gotchas
Free, funded by donations; the README reports insufficient funding.
Forks must mention the project visibly.

## What it is not
Not a service with real-time traffic.
It is not a server-side geocoding API.

## Alternatives
No alternative repository named in the README.

## For you
Watch: a good reference for on-device geographic processing, but not a data or MLOps tool.
