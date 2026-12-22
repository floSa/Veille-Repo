# khanhduytran0/LiveContainer

> **iOS launcher** that runs other applications inside a single one, for sideloading users.

## The problem
A free developer account limits you to three applications and ten identifiers installed by sideloading.

## What it actually does
You import IPA files; the guest application is signed with the same certificate or loaded with JIT.
The binary is modified then opened with `dlopen` in the host process.
Several data containers per application and windowed multitasking are offered.
`TweakLoader` injects tweaks into guest applications.

## How it is wired
```mermaid
flowchart TD
  UI["LCAppListView.swift"] --> BT["LCBootstrap.m"]
  UI --> ZS["ZSign/signing.cpp"]
  BT --> DY["Tweaks/Dyld.m"]
  BT --> TL["TweakLoader.m"]
  UI --> MT["MultitaskManager.swift"]
  MT --> LP["LiveProcess/main.m"]
```

## Trying it
No documented command: installation following the online guide, compilation in Xcode after setting `DEVELOPMENT_TEAM`.

## Cost and gotchas
iOS 15+ and AltStore or SideStore. Guest containers are not isolated from one another.
The README warns that closed third-party versions have access to the keychain and credentials.

## What it is not
Neither an emulator nor a hypervisor. Not every application works, and remote notifications are missing.

## Alternatives
No alternative named in the README.

## For you
Skip: an iOS sideloading tool unrelated to your job, and guests' data is exposed to one another.
