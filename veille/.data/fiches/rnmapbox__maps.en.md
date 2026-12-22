# rnmapbox/maps

> **Community React Native library to display Mapbox maps on iOS and Android.**

## The problem
The Mapbox mapping SDKs are native.
Without a bridge, a React Native app has to write iOS and Android code.

## What it actually does
JavaScript components (MapView, Camera, layers, sources) call native modules.
Offline maps, 3D terrain, Jest mocks and a web version.
Turn-by-turn navigation lives in a separate package.

## How it is wired
```mermaid
flowchart TD
  idx["index.js / src/Mapbox.ts"] --> comps["src/components"]
  comps --> specs["src/specs"]
  specs --> andr["android/src"]
  specs --> ios["ios/RNMBX"]
  style["style-spec/v8.json"] --> gen["scripts/autogenerate.mjs"]
  gen --> comps
```

## Trying it
```bash
yarn run ios
yarn run android
```

## Cost and gotchas
A Mapbox access token is mandatory; pricing is set by Mapbox and not detailed here.
React Native 0.79 or higher; the README is looking for maintainers.

## What it is not
It is not an official Mapbox product.
It is not a free, standalone mapping engine.

## Alternatives
No alternative named in the README.

## For you
Skip it for a data / AI profile: it is a mobile app building block, of no interest as long as you do not develop in React Native.
