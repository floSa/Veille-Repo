# osy/Jitterbug

> **iOS application** that launches apps with a debugger from another device to enable JIT.

## The problem
iOS forbids JIT compilation to applications outside a debugging context.

## What it actually does
It uses libimobiledevice and Wi-Fi pairing to launch an app on a second device.
A VPN tunnel lets a device debug itself.
The `jitterbugpair` tool generates the pairing file on a computer.

## How it is wired
```mermaid
flowchart TD
  A["JitterbugApp.swift"] --> CV["ContentView.swift"]
  CV --> D["DeviceListView.swift"]
  D --> F["JBHostFinder.m"]
  F --> H["JBHostDevice.m"]
  PR["JitterbugPair/main.c"] --> P["PairingsView.swift"]
  T["PacketTunnelProvider.swift"] --> L["LauncherView.swift"]
```

## Trying it
```bash
git submodule update --init --recursive
meson build && cd build && ninja
```

## Cost and gotchas
Installation by sideload, iOS developer image to be supplied. The VPN requires a paid developer account; Jitterbug Lite does without it.

## What it is not
Not a jailbreak nor an App Store app. Archived repository, last push in 2022: recent iOS versions may not work.

## Alternatives
No alternative repository named in the README.

## For you
Skip: abandoned and iOS-specific, no data use.
