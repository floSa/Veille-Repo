# hiddify/hiddify-app

> Cross-platform proxy **client** based on Sing-box, to import subscriptions and connect.

## The problem
Managing various proxy protocols and their subscriptions on each system requires separate, technical tools.

## What it actually does
Flutter application for Android, iOS, Windows, macOS and Linux.
It imports subscription links (Sing-box, V2ray, Clash), updates them and picks a node by latency.
The Sing-box engine, called through FFI or native channels, provides the tunnel.
Profiles and preferences are stored locally, with display of traffic and remaining days.

## How it is wired
```mermaid
flowchart TD
  W["UI Widgets"] --> N["State Notifiers"]
  N --> R["Repositories"]
  R --> D["Data Providers"]
  R --> S["singbox_service.dart"]
  S --> E["Moteur Sing-box"]
  X["Serveurs d'abonnement"] --> D
```

## Trying it
No documented command: the README offers the app stores and direct download, then points to the wiki.

## Cost and gotchas
The application is free, but you need a server or proxy subscription provided elsewhere, at your expense.
License not recognized by GitHub: read it before any reuse.

## What it is not
Not a VPN provider: no server is provided.
Not a reusable library. Trust rests on the server you configure.

## Alternatives
None named in the README.

## For you
A personal network tool unrelated to a data or AI pipeline: keep it only if you need to connect from a filtered country.
