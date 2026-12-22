# suversal/WrapPin

> Chinese-language iOS app that simulates the iPhone's location, for development and testing.

## The problem
Testing a location-based app requires moving around, or keeping a Mac with Xcode plugged in to simulate the position.

## What it actually does
It sets a fixed position, or simulates walking and driving along an Apple Maps route, via the location simulation service of Apple's developer tools. Pairing and local tunnel go through a Rust engine. It is a community fork of Roam Control, with a Simplified Chinese interface.

## How it is wired
```mermaid
flowchart TD
  WA["WrapPinApp.swift"] --> AM["AppModel.swift"]
  AM --> HV["HomeView.swift"]
  AM --> PS["PairingService.swift"]
  PS --> FFI["WrapPinPairingFFI/src/lib.rs"]
  AM --> LDS["LocalDeviceSessionCoordinator.swift"]
  LDS --> BTM["BuiltInTunnelManager.swift"]
  BTM --> PTP["PacketTunnelProvider.swift"]
```

## Trying it
```bash
shasum -a 256 文件名.ipa
```
The only command in the README (IPA verification, `文件名` = file name). Installation goes through iLoader, SideStore and LocalDevVPN.

## Cost and gotchas
A free Apple account is enough but the signature must be renewed every seven days; iOS 18 minimum, developer mode and pairing required. The PolyForm Noncommercial license forbids commercial use. Several scenarios remain to be validated on real hardware.

## What it is not
Neither a VPN nor an IP address change, and not the official upstream version. Some applications check other signals. Reserve it for your own devices.

## Alternatives
- bennix/WLOC: rewrites network location through a proxy, without developer mode.
- Yu9191/wloc: another variant of the same approach.

## For you
Skip for a data and MLOps profile: a niche, non-commercial mobile testing tool with a heavy sideload setup.
