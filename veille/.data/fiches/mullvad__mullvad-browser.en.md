# mullvad/mullvad-browser

> **Anti-tracking browser** from Mullvad and the Tor Project, to be used with a VPN.

## The problem
Ordinary browsers let themselves be followed by fingerprinting and trackers.
Tor Browser protects, but imposes the Tor network.

## What it actually does
A Tor Browser-like browser without the Tor network, designed to reduce tracking and fingerprinting.
Available on 64-bit Linux, Windows 10+ and macOS 14+.
The `main` branch contains only a README and publishing scripts; the code lives in the branches, tags and at the Tor Project.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> B["Branches et tags : code source"]
  R --> G["Tor Project GitLab"]
  B --> S1["scripts/create_draft_release.sh"]
  S1 --> S2["scripts/trigger_slack_webhook.sh"]
```

## Trying it
No documented command: download from the official page and check the signature; `.deb` and `.rpm` packages via the Mullvad repositories.

## Cost and gotchas
Free browser; a trusted VPN is advised and is paid for separately.
No license declared on the displayed branch.

## What it is not
It is neither a VPN nor Tor Browser: it does not hide the IP address on its own.
This repository is not the right place to read the code.

## Alternatives
Tor Browser, if network anonymity is required (cited in the README).

## For you
Watch for personal private browsing; no role in data or AI work.
