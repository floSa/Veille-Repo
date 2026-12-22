# nab138/iloader

> **Desktop application** that installs SideStore or IPA files on an iOS device.

## The problem
Installing apps from outside the store and managing pairing files is tedious.

## What it actually does
A Tauri application: the React interface calls Rust commands for the Apple account, the device via usbmuxd, pairing and signing.
Manages certificates and app identifiers.

## How it is wired
```mermaid
flowchart TD
  APP["src/App.tsx"] --> ID["AppleID.tsx"]
  APP --> DEV["Device.tsx"]
  ID --> ACC["account.rs"]
  DEV --> DRS["device.rs"]
  ACC --> LIB["lib.rs"]
  DRS --> LIB
  PAIR["pairing.rs"] --> DRS
```

## Trying it
```bash
bun i
bun tauri dev
bun tauri build
```

## Cost and gotchas
You sign in with your Apple ID: prefer a secondary account. Download only from official sources. 518 open issues.

## What it is not
Not an Apple tool; a rewrite has been announced.

## Alternatives
None presented as an alternative in the README.

## For you
Unrelated to data, skip it unless you have a personal need on iPhone.
