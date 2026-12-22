# Begzar/BegzarApp

> **Android VPN client** with free servers and a paid offering, for mostly Persian-speaking users.

## The problem
Accessing an open internet often requires technical configuration.
Servers change and have to be refreshed.

## What it actually does
The application connects in a few steps and updates the server list.
An optional Premium offering funds the infrastructure.
Since version 5.5.0, the code is closed; the old versions remain visible and the network engine is replaced by a stub.

## How it is wired
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> APPD["lib/app"]
  APPD --> MODS["lib/modules"]
  MODS --> COR["lib/core"]
  MODS --> STUB["engine_stub"]
  APPD --> IOSP["ios/PacketTunnel"]
  APPD --> AND["android/app"]
```

## Trying it
No command documented: install the APK from the releases.

## Cost and gotchas
Free with a Premium offering.
The promise of no data collection cannot be verified on the recent closed-source versions.

## What it is not
It is no longer free software despite the repository's MIT license.
The published code does not allow rebuilding the distributed application.

## Alternatives
No alternative named in the README.

## For you
Skip it: a closed-source VPN cannot be audited, and it has no data use.
