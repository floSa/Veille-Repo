# GameTec-live/ChameleonUltraGUI

> **Cross-platform graphical interface** for driving Chameleon Ultra and Lite devices.

## The problem
The Chameleon Ultra is a contactless card reader and emulator.
Without an interface, driving it from a computer or a phone is inconvenient.

## What it actually does
A Flutter application for Windows, Linux, macOS, iOS and Android, which communicates with the device.
Part of the processing is written in native C (`src/`).
A synchronization service, described by `PROTOCOL.md`, exists with a Rust server, a TypeScript worker and a web interface.
Translations go through Crowdin.

## How it is wired
```mermaid
flowchart TD
  LIB["lib/ main.dart"] --> SRC["src/ bucketsort.c"]
  LIB --> PROTO["sync/PROTOCOL.md"]
  PROTO --> SERV["sync/server/"]
  PROTO --> WORK["sync/worker/"]
  WEB["sync/web/"] --> SERV
  TEST["test/"] --> LIB
```

## Trying it
```bash
sudo systemctl disable --now modemmanager
```
This is the only command in the README (Linux recommendation, to avoid interference). The application is installed from the Releases or the stores.

## Cost and gotchas
The application is free, but the Chameleon Ultra or Lite device has to be bought.
On Linux, add the user to the `dialout` group (or `uucp` on Arch); `zenity` may be needed under KDE.

## What it is not
Not useful without the hardware.
Copying or emulating badges that do not belong to you is illegal under most legal frameworks.
The APK from GitHub is not compatible with the Google Play version.

## Alternatives
None named in the README.

## For you
Skip: a companion to RFID hardware, unrelated to data, AI or MLOps.
