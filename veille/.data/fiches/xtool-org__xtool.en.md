# xtool-org/xtool

> An **Xcode replacement** for building and installing iOS apps from Linux or WSL.

## The problem
Developing for iOS normally requires a Mac with Xcode.

## What it actually does
It builds a SwiftPM package into an iOS app.
It signs then installs the app on a device.
It talks to Apple's developer services and provides the `XKit` library.

## How it is wired
```mermaid
flowchart TD
  XT["XTool.swift"] --> DV["DevCommand.swift"]
  DV --> PK["Packer.swift"]
  DV --> DS["DeveloperServices"]
  DS --> GS["GrandSlamClient.swift"]
  XT --> IN["InstallCommand.swift"]
  IN --> SG["RCodesignSigner.swift"]
  SG --> AI["AppInstaller.swift"]
```

## Trying it
```bash
xtool --help
```
Installation is described in the linked documentation, with no command in the README.

## Cost and gotchas
You need an Apple ID, a Darwin SDK and a device. The limits of the free account are not documented here.

## What it is not
Not an iOS editor or simulator.
Classic Xcode projects are not the point: you work in SwiftPM.

## Alternatives
No alternative named in the README.

## For you
Skip: native iOS development falls outside a data or MLOps profile.
