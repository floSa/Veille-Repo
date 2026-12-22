# Johnshall/Shadowrocket-ADBlock-Rules-Forever

> **Shadowrocket rules** regenerated every day, to filter ads and route traffic on iOS.

## The problem
Maintaining lists of blocked, direct or proxied domains by hand is tedious.

## What it actually does
A Python script converts GFWList, EasyList and other sources into rule files.
Variants: blacklist, whitelist, China and world split, return to China, ads only.
Publication is daily, at 8 a.m. Beijing time.
You load a file by URL or QR code in the app.

## How it is wired
```mermaid
flowchart TD
  R["readme.md"] --> B["sr_top500_banlist.conf"]
  R --> W["sr_top500_whitelist.conf"]
  R --> C["sr_cnip.conf"]
  B --> BA["banlist_ad.conf"]
  R --> A["sr_ad_only.conf"]
```

## Trying it
No documented commands: in Shadowrocket, Configuration tab, you paste the file's URL and then download.

## Cost and gotchas
The rules are free, but the Shadowrocket app and a proxy are needed.
HTTPS interception requires trusting a root certificate: a risk to weigh.

## What it is not
Not a VPN access nor a proxy.
Ad filtering is not guaranteed to be complete, especially for video. Geared toward use from China.

## Alternatives
- LOWERTOP/Shadowrocket: source of the ready-to-use configurations.
- blackmatrix7/ios_rule_script: another rule base used here.

## For you
Unrelated to data or AI and targeted at China: no reason to follow it.
