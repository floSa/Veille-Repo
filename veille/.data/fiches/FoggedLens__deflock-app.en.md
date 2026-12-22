# FoggedLens/deflock-app

> **Mobile application for mapping surveillance cameras in OpenStreetMap.**

## The problem
License plate readers and public cameras are multiplying without an open inventory.
Entering them by hand into OpenStreetMap is tedious.

## What it actually does
Adds, edits and deletes devices with direction and manufacturer, via profiles.
Works offline with downloaded areas and an upload queue authenticated with OAuth.
Alerts you when approaching a recorded device.

## How it is wired
```mermaid
flowchart TD
  HOME["home_screen.dart"] --> MAP["map_view.dart"]
  MAP --> PROV["map_data_provider.dart"]
  PROV --> OVP["overpass_service.dart"]
  PROV --> OFF["offline_area_service.dart"]
  MAP --> SHEET["add_node_sheet.dart"]
  SHEET --> QUEUE["upload_queue_state.dart"]
  QUEUE --> UP["uploader.dart"]
```

## Trying it
```bash
brew install --cask flutter
brew install cocoapods
flutter pub get
./gen_icons_splashes.sh
cp build_keys.conf.example build_keys.conf
./do_builds.sh
```

## Cost and gotchas
Free, but publishing requires an OpenStreetMap account. Building requires OSM OAuth2 credentials.

## What it is not
It is not a camera detector: it relies on contributions.
The "suspected" sites derived from permits are not confirmed devices.

## Alternatives
None cited in the README.

## For you
Worth watching as a source of open geographic data on surveillance; the application itself serves citizen contribution.
