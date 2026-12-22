# SagerNet/sing-box-for-apple

> Experimental iOS, macOS and tvOS client for the sing-box proxy platform.

## The problem
Using sing-box on an Apple device requires an interface and a network extension integrated into the system.

## What it actually does
According to the code, iOS, macOS and tvOS applications share the SwiftUI views and the profile database. Commands go over XPC to tunnel extensions that move the traffic. The README gives only one sentence.

## How it is wired
```mermaid
flowchart TD
  SFI["SFI iOS"] --> APL["ApplicationLibrary"]
  SFM["SFM macOS"] --> APL
  SFT["SFT tvOS"] --> APL
  APL --> DB["Library/Database"]
  APL --> NET["Library/Network"]
  NET --> PTP["PacketTunnelProvider.swift"]
  NET --> HLP["HelperService"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free. You need Xcode and an Apple signature with network extension entitlements to compile, plus your own proxy server. Licence to check.

## What it is not
It is not a VPN service: no server provided. Documentation is almost absent from the repo.

## Alternatives
None named in the README.

## For you
Skip: an experimental network tool unrelated to data or ML.
