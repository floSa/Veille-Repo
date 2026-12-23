# mekos2772/ios-location-spoofer

> **Proxy modules** that rewrite Apple's location response to change an iPhone's position.

## The problem
Changing the position an iPhone computes usually requires a computer, a jailbreak or a developer account. This repository goes through the HTTPS decryption of a proxy app installed on the phone.

## What it actually does
A script intercepts the `/clls/wloc` response and replaces the coordinates of the Wi-Fi access points and cell towers, without touching the other fields.
Modules are provided for Shadowrocket, Surge, Loon, Quantumult X and Stash.
An optional map picker (Node with SQLite, or Cloudflare Worker) serves the coordinates, with tokens and an admin console.
The hardware GPS is not modified.

## How it is wired
```mermaid
flowchart TD
  M["ios-location-spoofer.sgmodule"] --> P["Application de proxy"]
  A["Service de localisation Apple"] --> P
  P --> S["location-spoofer.js"]
  S --> I["iPhone"]
  UI["location-picker/server.js"] --> DB[("db.js")]
  UI --> C["Configuration distante"]
  C --> S
```

## Trying it
```bash
TOKEN=$(openssl rand -hex 24) PORT=8080 node server.js
```
```bash
cd location-picker
{ echo "TOKEN=$(openssl rand -hex 24)"; echo "ADMIN_TOKEN=$(openssl rand -hex 24)"; } > .env
docker compose up -d
```
The modules themselves are imported from the proxy app, without a command.

## Cost and gotchas
You have to install and trust a root certificate on the phone: the proxy can then decrypt the traffic of the listed domains.
Since iOS 26, the location cache requires a reboot. The Node map picker requires Node 24 or later.

## What it is not
Not a GPS simulation: with a good satellite signal, iOS may ignore the network position.
The documentation is in Chinese, and use may breach the terms of apps that check location.

## Alternatives
- acheong08/ios-location-spoofer: the original research this repository derives from, preferable for understanding the protocol.

## For you
Skip: unrelated to data or MLOps, and the setup requires a decryption certificate on your phone.
