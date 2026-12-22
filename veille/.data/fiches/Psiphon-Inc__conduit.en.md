# Psiphon-Inc/conduit

> **Volunteer relay** for Psiphon, mobile and CLI, to help censored internet users connect.

## The problem
People subject to censorship need access points, provided by volunteers.

## What it actually does
Runs the inproxy of psiphon-tunnel-core on Android, Mac or the command line.
The React Native (Expo) app calls a native module, configured by `app.json` and plugins.
A separate CLI in `cli/` offers the same function.

## How it is wired
```mermaid
flowchart TD
  A["src/entrypoint.js"] --> B["src/app"]
  B --> C["src/components"]
  B --> D["modules/expo-psiphon-tunnel-core"]
  E["app.json"] --> F["plugins withConduitAndroid"]
  F --> D
  G["cli/cmd et cli/internal"] --> D
```

## Trying it
```bash
npm install
npm run android
```

## Cost and gotchas
Development requires a Psiphon configuration file, to be requested by email, and Git LFS.
Relaying consumes bandwidth; the iOS app is not published.

## What it is not
It is not a VPN for you: you provide the relay to others.
It does not work without the Psiphon network.

## Alternatives
None named in the README.

## For you
Skip for work monitoring, since it is a civic commitment with no data or AI value.
