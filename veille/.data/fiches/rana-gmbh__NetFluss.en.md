# rana-gmbh/NetFluss

> **Network monitor** in the macOS menu bar, with throughput, statistics, VPN and speed test.

## The problem
macOS does not permanently show throughput or which applications consume the connection. You have to juggle several utilities.

## What it actually does
Displays upload and download rates, interface cards and up to a year of history.
The Network Slice window ranks hosts, services and applications via `netstat`, without packet capture.
Includes a VPN client (OpenVPN, WireGuard, IKEv2) and reads the bandwidth of Fritz!Box, UniFi, OpenWRT and OPNsense routers.
The file tree also shows a Windows application in `windows/`.

## How it is wired
```mermaid
flowchart TD
  App["Netfluss.swift"] --> UI["StatusBarController.swift"]
  UI --> Mon["NetworkMonitor.swift"]
  Mon --> Cli["PrivilegedHelperManager.swift"]
  Cli --> Helper["NetflussPrivilegedHelper/main.swift"]
  UI --> VPN["VPNManager.swift"]
  UI --> Slice["NetworkSliceManager.swift"]
  UI --> Speed["SpeedTestManager.swift"]
```

## Trying it
```bash
brew tap rana-gmbh/netfluss
brew trust rana-gmbh/netfluss
brew install --cask netfluss
```

## Cost and gotchas
Free, macOS 13 minimum. DNS and Ethernet reset go through a privileged helper that you must approve. The external IP is requested from `ipwho.is`.

## What it is not
Neither a firewall nor a packet analyzer. The speed test follows the default route, with no interface choice. Building requires Swift 5.10 or later.

## Alternatives
None named in the README.

## For you
Skip for data work: a macOS desktop convenience, useful only if you watch your dataset transfers.
