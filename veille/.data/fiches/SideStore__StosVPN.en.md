# SideStore/StosVPN

> **Local iOS VPN that lets SideStore and StikJIT enable JIT offline.**

## The problem
Enabling JIT on apps installed outside the App Store requires a network tunnel, often unstable.

## What it actually does
Creates a local VPN on the device through a network tunnel extension. A SwiftUI application configures and starts it; the extension processes the packets. The README advertises offline mode, without detail.

## How it is wired
```mermaid
flowchart TD
  SAP["StosVPNApp.swift"] --> CV["ContentView.swift"]
  CV --> PTP["PacketTunnelProvider.swift"]
  CV --> LOC["Localizable.strings"]
  PTP --> ENT["TunnelProv.entitlements"]
  PBX["project.pbxproj"] --> SAP
  PBX --> PTP
```

## Trying it
No command documented in the README.

## Cost and gotchas
iOS network extensions require special Apple entitlements (diagram simplified from the code). Licence not identified.

## What it is not
It is not a privacy VPN: nothing says it leaves the device. Documentation is almost absent.

## Alternatives
None cited in the README.

## For you
Skip: an iOS sideloading building block, of no data or AI use.
