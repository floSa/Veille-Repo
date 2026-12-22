# barbeau/gpstest

> **Android app** for testing GNSS satellite signals, for developers and the geolocation-curious.

## The problem
Knowing what a phone's receiver actually picks up, and with what accuracy, is not obvious.

## What it actually does
Displays GPS, GLONASS, BeiDou, Galileo, QZSS, IRNSS and SBAS satellites, with dual frequency if the hardware allows.
Lets you log GNSS data for analysis.
A watch app accompanies the phone one.

## How it is wired
```mermaid
flowchart TD
  BG["build.gradle"] --> LIB["library/src"]
  APP["GPSTest/src"] --> LIB
  WEAR["wear/src"] --> LIB
  DATA["device_models_supplement.csv"] --> SCR["database.js"]
  FL["fastlane/metadata"] --> APP
```

## Trying it
No documented command; the README points to an installation section and to building with Android Studio.

## Cost and gotchas
Free, Apache-2.0. Dual frequency requires Android 8.0 and compatible hardware.

## What it is not
Not a navigation or mapping app.
The measured accuracy depends entirely on the phone.

## Alternatives
None named in the README.

## For you
Skip in general; bring it out if you need to collect raw GNSS data for a localisation model.
