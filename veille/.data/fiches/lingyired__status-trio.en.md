# lingyired/status-trio

> **macOS application** combining Wi-Fi, battery and volume into a single icon, for Mac users.

## The problem
The menu bar fills up with separate icons for information that is checked together.

## What it actually does
Shows a combined icon in the menu bar or the Dock, with Wi-Fi, Bluetooth, battery and audio panels.
Up to 20 text or ring instances (throughput, power, CPU, memory).
Updates signed with Sparkle; twelve languages.

## How it is wired
```mermaid
flowchart TD
  CORE["StatusTrioCore"] --> PRO["PowerHelperProtocol"]
  PRO --> HLP["StatusTrioPowerHelper"]
  CORE --> DDC["DDCPrivateAPI"]
  CORE --> AIR["AirPodsAudioContext"]
  SCR["scripts/build-app.sh"] --> PKG["Package.swift"]
  PKG --> CORE
```

## Trying it
```bash
brew install --cask status-trio
git clone https://github.com/lingyired/status-trio.git
cd status-trio
swift run StatusTrio
```

## Cost and gotchas
Free, Apache-2.0. Building requires Swift 6 and the macOS 26 SDK; optional anonymous statistics, turned off on update.
The charge limit uses a private Apple interface.

## What it is not
Not a network manager: switching Wi-Fi sends you to System Settings.
Validation on macOS Ventura is still pending.

## Alternatives
None named in the README.

## For you
Skip it for data work: a Mac interface comfort, useful only if you want to watch CPU and memory at a glance.
