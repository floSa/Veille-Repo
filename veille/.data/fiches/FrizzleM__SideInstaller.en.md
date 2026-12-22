# FrizzleM/SideInstaller

> **iOS application** that installs SideStore and LiveContainer on the iPhone, without a computer.

## The problem
Installing SideStore usually requires a PC or a Mac, which many people do not have.

## What it actually does
Handles pairing, Apple account sign-in, signing and installation of SideStore on the device itself, with LiveContainer as an option. SwiftUI interface, Rust core. Certificate management.

## How it is wired
```mermaid
flowchart TD
  V["ContentView.swift"] --> E["Engine.swift"]
  E --> P["PairingController.swift"]
  E --> D["SideStoreDownloader.swift"]
  E --> FFI["rust-core lib.rs"]
  FFI --> A["account.rs"]
  A --> S["apple_session.rs"]
```

## Trying it
No documented command: install from the official page sideinstaller.net, with LocalDevVPN active.

## Cost and gotchas
You enter your Apple credentials: use only official sources, malicious copies exist. On iOS 18.0 to 26.7, a pairing file obtained on a PC is still needed; iOS 17 and earlier are not supported. Redistributing the binaries is forbidden without consent.

## What it is not
Not a jailbreak or an app store. The privacy promise covers this repository, not forks.

## Alternatives
No alternative named in the README.

## For you
Skip: installing apps on iPhone, outside your job, and it handles your Apple credentials.
