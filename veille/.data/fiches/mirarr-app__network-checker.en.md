# mirarr-app/network-checker

> **Network toolbox** for Android, Windows and Linux, tailored to internet filtering in Iran.

## The problem
When a network is filtered, you do not know which domains, DNS servers or CDN addresses remain reachable.
Testing by hand takes a long time.

## What it actually does
It tests domains, measures DNS latency and searches for accessible Cloudflare or Akamai edge addresses.
It rewrites Vless configurations with other addresses and generates Netlify configurations.
The CDN scan drives an embedded Xray binary, and diagnostics are ready to be analyzed by an AI.

## How it is wired
```mermaid
flowchart TD
  MD["main.dart"] --> HOME["features/home/home_screen.dart"]
  HOME --> EIP["edge_ip_checker_controller.dart"]
  HOME --> CDN["cdn_config_scan_controller.dart"]
  EIP --> ES["edge_ip_scanner.dart"]
  CDN --> CS["cdn_config_scanner.dart"]
  CS --> XP["xray_process_manager.dart"]
  XP --> AND["jniLibs libxray.so"]
```

## Trying it
Download the Android, Windows or Linux version. On Linux, for a large scan:
```bash
ulimit -S -c unlimited -d unlimited -f unlimited -i unlimited -l unlimited -m unlimited -n 65535 -q unlimited -s unlimited -t unlimited -u 65535 -v unlimited -x unlimited
```

## Cost and gotchas
Free, under GPL-3.0. The CDN scan requires your own Xray JSON configuration.
Running address scans may violate local or operator rules.

## What it is not
It is not a VPN: it diagnoses and prepares configurations.
It targets a specific network context, not enterprise monitoring.

## Alternatives
None presented as a replacement; DNS-XS and other tools are only cited as inspirations.

## For you
Ignore, because the use addresses filtering in Iran and brings nothing to data or MLOps work.
