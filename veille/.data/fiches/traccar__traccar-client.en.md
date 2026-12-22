# traccar/traccar-client

> **Mobile application that sends GPS position to your own Traccar server.**

## The problem
Tracking services host your positions on their side.
You need a mobile transmitter for a server you control.

## What it actually does
Sends the position in the background at adjustable intervals.
Configurable accuracy and data consumption.
Setup possible by QR code; compatible with third-party GPS platforms.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> MS["main_screen.dart"]
  MS --> ST["status_screen.dart"]
  MS --> SET["settings_screen.dart"]
  ST --> GEO["geolocation_service.dart"]
  GEO --> CFG["configuration_service.dart"]
  SET --> PREF["preferences.dart"]
  CFG --> PREF
```

## Trying it
```bash
flutter pub get
flutter run
```

## Cost and gotchas
Free, but you need a Traccar server. Background tracking depends on permissions and battery.

## What it is not
It is neither the server nor the map.
On its own, the application does not display trips.

## Alternatives
None cited in the README.

## For you
Watch for collecting GPS traces to analyze while keeping control of the data.
