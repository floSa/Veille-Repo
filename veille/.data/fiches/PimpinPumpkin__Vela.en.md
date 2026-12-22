# PimpinPumpkin/Vela

> Open **Android maps** with Google traffic and reviews without an account, for de-Googled phones.

## The problem
Without Google services there is no Google Maps; open data alone lacks reviews, opening hours and traffic.

## What it actually does
Displays an OpenStreetMap map with places from Overture and AllThePlaces.
Search, place pages and routes with traffic query Google's public web endpoints, anonymously.
Offline maps and navigation, local voice, public transport, and a mode with no calls to Google at all.

## How it is wired
```mermaid
flowchart TD
  APP["app/src Compose"] --> CORE["core/src"]
  CORE --> OSM["osmand-shaded"]
  TOOLS["tools/bake-schedule.json"] --> CORE
  REG["tools/region-cuts"] --> TOOLS
  CAL["calibration.json"] --> CORE
  DPAD["dpad_test_suite"] --> APP
```

## Trying it
```bash
apksigner verify --print-certs vela-maps-*.apk
```
Installation goes through Obtainium, Vela's F-Droid repository or the APK from the Releases.

## Cost and gotchas
Free, GPL-3.0, in beta. Google sees your IP, your queries and the area displayed.
If Google changes its responses, the dependent features may break despite the remote repair mechanism.

## What it is not
Not an official Google Maps client, nor a fully Google-free solution by default.
Offline quality depends on local OpenStreetMap coverage.

## Alternatives
No competing application named as a repository in the README.

## For you
Worth following for its open geographic data pipeline (Overture, AllThePlaces); as a dependency, the unofficial calls remain fragile.
