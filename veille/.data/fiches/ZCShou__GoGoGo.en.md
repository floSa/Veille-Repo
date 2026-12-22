# ZCShou/GoGoGo

> **GPS position simulator** for Android, with routes and a joystick, for location testing.

## The problem
Testing a location-aware application without moving around requires supplying fake positions.

## What it actually does
Picks a point or a route on a map and simulates it through Android's mock location interface.
Floating joystick, adjustable speeds, favourites and GPX import or export.
Relies on the Baidu map SDK; generally no root.

## How it is wired
```mermaid
flowchart TD
  UI["app/src activités"] --> SVC["Service de position"]
  UI --> MAP["SDK Baidu app/libs"]
  GPX["Fichiers GPX"] --> UI
  SVC --> SYS["Position fictive Android"]
  BG["app/build.gradle"] --> UI
  KS["keystore/GoGoGo.jks"] --> BG
```

## Trying it
No documented command: install the APK from the Releases then set it as the mock location app.

## Cost and gotchas
Android 10+ on ARM64. Some features require an account and a membership.
Deceiving services that rely on location may breach their terms.

## What it is not
Not a guarantee that other applications accept the simulated position.

## Alternatives
No alternative named in the README.

## For you
Skip it, as it is a mobile testing tool with paid features, outside the data field.
