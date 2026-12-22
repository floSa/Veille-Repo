# wanghongenpin/proxypin

> **Capture and inspection** of HTTP(S) traffic on desktop and mobile, for debugging.

## The problem
Seeing what a mobile application really sends requires configuring a proxy by hand.

## What it actually does
Captures traffic through a local VPN, with device pairing by QR code.
Filters, searches, rewrites, blocks or mocks responses, with JavaScript scripts.
History and HAR export.

## How it is wired
```mermaid
flowchart TD
  APP["plugin VPN Android"] --> SVC["ProxyVpnService.kt"]
  SVC --> MGR["ConnectionManager.kt"]
  MGR --> IO["SocketNIODataService"]
  IO --> W["ClientPacketWriter.kt"]
  IOS["PacketTunnelProvider"] --> H["ConnectionHandler.swift"]
```

## Trying it
No command documented; download from the releases, the App Store or Google Play.

## Cost and gotchas
Free. On Mac, manually allow the unsigned application. HTTPS inspection gives access to sensitive data: only analyse your own traffic.

## What it is not
Not a privacy VPN.
The README does not describe certificate installation.

## Alternatives
None named in the README.

## For you
Worth watching: handy for debugging the API calls of a mobile application.
