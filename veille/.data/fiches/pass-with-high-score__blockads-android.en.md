# pass-with-high-score/blockads-android

> **Android ad blocker using local DNS filtering, with or without root.**

## The problem
Ads, trackers and malicious domains get through every application on the phone.
A browser blocker does not cover the rest.

## What it actually does
DNS requests go through a local VPN or iptables and are filtered by a Go tunnel.
Built-in lists, custom rules, DoH, query log.
Optional HTTPS filtering by interception limited to the chosen browsers.

## How it is wired
```mermaid
flowchart TD
  app["app/ : Compose"] --> tun["tunnel/ : blocker.go"]
  tv["blockadstv/"] --> tun
  tun --> int["tunnel/internal/"]
  rules["rules/"] --> app
  build["build_tunnel.sh"] --> aar["tunnel.aar"]
  aar --> app
```

## Trying it
```bash
git clone --filter=blob:limit=1m https://github.com/pass-with-high-score/blockads-android.git
cd blockads-android
./gradlew assembleDebug
```

## Cost and gotchas
JDK 17 and Android SDK 36 to build.
HTTPS filtering requires installing a root certificate; crash reports and telemetry are optional.

## What it is not
It is not an anonymity VPN: the tunnel stays local.
Applications with certificate pinning are not filtered over HTTPS.

## Alternatives
No alternative named in the README.

## For you
Worth watching for your phone; only enable HTTPS interception knowingly, since it gives the application a view of browser traffic.
