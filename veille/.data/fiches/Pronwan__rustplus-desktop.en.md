# Pronwan/rustplus-desktop

> **Unofficial Windows application to follow your Rust server from the PC.**

## The problem
The Rust companion app is consulted on a phone.
Map, alarms and smart devices are impractical while playing.

## What it actually does
Pairs servers, displays the map and events, controls smart devices.
Adds base and boat builders, overlay widgets, an AI companion and Alexa, Discord or Telegram integrations.
Some features go through a cloud service.

## How it is wired
```mermaid
flowchart TD
  SLN["RustPlusDesk.sln"] --> APP["src/RustPlusDesktop"]
  PROPS["Directory.Build.props"] --> APP
  TEST["RustPlusDesktop.Tests"] --> APP
  BUILD["tools/build.cmd"] --> SLN
  VER["bump-version.mjs"] --> ISS["Setup.iss"]
  ISS --> APP
```

## Trying it
No documented commands in the README: download `RustPlusDesk-Setup.exe` from the releases.

## Cost and gotchas
Some features are reserved for the paid tier. The AI companion uses your own key. Telemetry of startup crashes is mentioned.

## What it is not
It is not affiliated with Facepunch, which asked for some features to be removed.
Windows only.

## Alternatives
None cited as an alternative in the README.

## For you
Skip: a gaming tool, unrelated to data or AI beyond an embedded assistant.
