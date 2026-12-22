# meshtastic/Meshtastic-Apple

> Apple **client** for the Meshtastic LoRa mesh radio network, meant for radio owners.

## The problem
Without a mobile network, communicating requires mesh radios and an app to drive them.

## What it actually does
Channel and direct messaging over Bluetooth, TCP or serial port.
Node map, full radio configuration, telemetry and TAK integration.
iOS, iPadOS, macOS, watchOS and visionOS clients.

## How it is wired
```mermaid
flowchart TD
  APP["Meshtastic/"] --> SH["Shared/"]
  W["Watch App"] --> SH
  WID["Widgets/"] --> SH
  SH --> PROTO["MeshtasticProtobufs/"]
  PY["project.yml"] --> APP
  T["MeshtasticTests/"] --> APP
```

## Trying it
```sh
git clone git@github.com:meshtastic/Meshtastic-Apple.git
cd Meshtastic-Apple
./scripts/setup-hooks.sh
open Meshtastic.xcworkspace
```

## Cost and gotchas
Free app, but a Meshtastic radio is required; building it needs Xcode on a Mac.

## What it is not
Not a network in itself nor a replacement for the internet.
AI search in the help requires iOS 26.

## Alternatives
Not documented in the README.

## For you
Ignore unless you collect sensor data outside network coverage, since everything depends on dedicated radio hardware.
