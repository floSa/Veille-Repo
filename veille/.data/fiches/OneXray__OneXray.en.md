# OneXray/OneXray

> **Cross-platform Xray client for connecting to your own proxy servers.**

## The problem
Configuring Xray on phone and computer from JSON files is tedious.

## What it actually does
Imports share links, Xray JSON and subscriptions, and groups servers.
Offers smart, custom or raw routing.
Claims no account, advertising or tracking.

## How it is wired
```mermaid
flowchart TD
  main["lib/main.dart"] --> pages["lib/pages"]
  pages --> service["lib/service"]
  service --> core["lib/core"]
  service --> pigeon["pigeon/message.dart"]
  pigeon --> swift["PacketTunnelProvider.swift"]
  pigeon --> andr["android/app"]
```

## Trying it
No documented command: install from the official store, add a server then start the VPN.

## Cost and gotchas
Free client, but you must supply the server or subscription yourself. Remove credentials from configurations before sharing them.

## What it is not
It is not a VPN service: no access or server is provided. The licence includes an exception for VPN providers.

## Alternatives
No alternative named in the README.

## For you
Skip, as it is a personal networking client adding nothing to data or AI.
