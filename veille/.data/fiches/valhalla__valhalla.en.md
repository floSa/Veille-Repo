# valhalla/valhalla

> **Routing engine** on OpenStreetMap data, with isochrones, matrices and map matching.

## The problem
Computing travel times at large scale through a commercial API is expensive and rules out offline use.

## What it actually does
Cuts OpenStreetMap into graph tiles, then computes routes, time and distance matrices, isochrones, elevation sampling, GPS trace matching and tour optimisation. Costs are adjustable at runtime. Available as an HTTP API, in one-shot mode, and through Python, NodeJS or Rust.

## How it is wired
```mermaid
flowchart TD
  LUA["lua/graph.lua"] --> MJO["src/mjolnir"]
  MJO --> BAL["src/baldr tuiles"]
  BIN["src/bindings"] --> LOK["src/loki"]
  LOK --> THO["src/thor"]
  LOK --> MEI["meili map matching"]
  THO --> BAL
  MEI --> BAL
```

## Trying it
```bash
npm install @valhallajs/valhallajs
cargo add valhalla
```
The PyPI package `pyvalhalla` also provides the executables.

## Cost and gotchas
Free. You must build the tiles, which is costly over a large area (resources not quantified in the README). The demo server is rate limited. On Windows, not everything is supported.

## What it is not
It is neither a map nor a geocoder. Quality depends on OpenStreetMap data, with no real-time traffic announced here.

## Alternatives
None named as a replacement; OSRM is only cited for its usage policy.

## For you
A very good candidate if you build geographic features (access times, isochrones, map matching), otherwise nothing to do.
