# mullvad/mullvadvpn-app

> **Official Mullvad VPN client for desktop and mobile, with daemon, interface and command line.**

## The problem
A poorly designed VPN client leaks traffic or DNS queries outside the tunnel.

## What it actually does
A Rust daemon drives the firewall, DNS and WireGuard tunnel, with quantum resistance, multihop and obfuscation.
Electron graphical interfaces, command line, Android and iOS (separate implementation).
The code is audited by external parties every two years, with published reports.

## How it is wired
```mermaid
flowchart TD
  DESK["desktop/packages"] --> DAEMON["mullvad-daemon"]
  CLI["mullvad-cli"] --> DAEMON
  AND["android/app"] --> DAEMON
  DAEMON --> TALPID["talpid-core"]
  TALPID --> WG["talpid-wireguard"]
  IOS["ios/MullvadVPN"] --> MIOS["mullvad-ios"]
  MIOS --> TALPID
```

## Trying it
```bash
git clone https://github.com/mullvad/mullvadvpn-app.git
cd mullvadvpn-app
git submodule update --init
```

## Cost and gotchas
The code is free software under GPL-3.0, but use goes through the Mullvad service.
Avoid recursive cloning, which is very heavy; under GNOME the icon may require an extension.

## What it is not
Not a self-hosted VPN nor a generic client: it is made for the Mullvad service.

## Alternatives
No alternative named in the README.

## For you
Watch as a reference of careful Rust architecture, and use only if you are looking for a commercial VPN.
