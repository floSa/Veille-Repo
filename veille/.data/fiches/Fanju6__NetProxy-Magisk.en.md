# Fanju6/NetProxy-Magisk

> **System-wide transparent proxy module** for rooted Android, built on sing-box.

## The problem
Routing all of an Android device's traffic through a proxy, with per-application rules, cannot be done without root access.

## What it actually does
Captures TCP, UDP and DNS through eBPF or TUN, including tethering.
Imports nodes and subscriptions, tests their throughput, picks automatically or by hand.
Per-application blocklists and allowlists, switching based on the Wi-Fi network, per-app management, WebUI or CLI.

## How it is wired
```mermaid
flowchart TD
  AND["src/android/ gestionnaire"] --> MOD["src/module/"]
  MOD --> NAT["src/native/ Go"]
  WUI["src/webui/"] --> NAT
  AG["AGENTS.md contrats"] --> NAT
  TST["tests/"] --> MOD
```

## Trying it
No documented command: download the `NetProxy` zip from Releases, flash it in Magisk, KernelSU or APatch, then import nodes.

## Cost and gotchas
Rooted arm64 Android required. You have to supply the proxy servers yourself.
eBPF mode depends on the device's capabilities.

## What it is not
It is not a VPN or node provider.
It is not usable without root.

## Alternatives
reF1nd/sing-box: the proxy core used, to configure it directly.
SagerNet/sing-box: the upstream project, outside Android or without a module.

## For you
Skip, since it is a networking tool for rooted phones, outside the data and AI field.
