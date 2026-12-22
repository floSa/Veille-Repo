# fleaflet/flutter_map

> **Mapping client** written in pure Dart for cross-platform Flutter applications.

## The problem
Displaying a map in a Flutter app without depending on a single provider.

## What it actually does
Public API exported by `lib/flutter_map.dart`.
Layers, geometry and coordinate systems, covered by tests and a benchmark.
Cross-platform example application.
No imposed tie to a tile provider.

## How it is wired
```mermaid
flowchart TD
  ex["example/lib/main.dart"] --> fm["lib/flutter_map.dart"]
  ps["pubspec.yaml"] --> fm
  fm --> ls["lib/src"]
  tl["test/layer"] --> ls
  tg["test/geo"] --> ls
  bm["benchmark/crs.dart"] --> ls
```

## Trying it
```bash
# Aucune commande documentée : voir la documentation et pub.dev.
```

## Cost and gotchas
Free BSD-3 library; the tiles come from a server you choose, with its terms and sometimes its bill.

## What it is not
Not a map or geocoding provider.
Not usable outside Flutter.

## Alternatives
No alternative named in the README.

## For you
Watch it only if you have to ship a mobile app displaying geographic data; useless for analysis in Python.
