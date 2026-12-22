# 2dust/v2rayNG

> An **Android proxy client** for the Xray and v2fly cores, the mobile version of v2rayN.

## The problem
Using a V2Ray proxy on a phone requires an interface to manage profiles and connection.

## What it actually does
An Android application that sets up a local VPN and relies on a core compiled in Go.
It uses geoip and geosite files for routing, which can be downloaded or imported by hand.
GPG-signed releases.

## How it is wired
```mermaid
flowchart TD
  ui["ui"] --> vm["ViewModels"]
  vm --> config["handler : AngConfigManager"]
  config --> service["V2RayVpnService"]
  service --> native["AndroidLibXrayLite"]
  config --> assets["geoip et geosite"]
```

## Trying it
No usage command documented: download from the Releases page.

## Cost and gotchas
Free, but you need your own proxy server. The core included in the repository's aar is probably outdated if you compile it yourself.

## What it is not
Not a VPN provider. The desktop version is a separate project.

## Alternatives
- 2dust/v2rayN: the computer version.

## For you
A personal network tool on mobile, unrelated to data or MLOps.
