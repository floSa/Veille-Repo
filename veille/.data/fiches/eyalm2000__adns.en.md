# eyalm2000/adns

> **Private DNS client** for Android with a native NextDNS dashboard.

## The problem
Changing private DNS means digging through the settings, and NextDNS is mostly managed through the web.

## What it actually does
Enables or disables Android's private DNS (DNS over TLS) without a VPN, with per-Wi-Fi rules and a quick tile. Manages NextDNS profiles, logs and statistics, and links them to the device's DNS.

## How it is wired
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  LV["gradle/libs.versions.toml"] --> AB
  AB --> AS["app/src"]
  AB --> PR["app/proguard-rules.pro"]
  AS --> FL["fastlane/metadata"]
```

## Trying it
```bash
./gradlew assembleDebug
```

## Cost and gotchas
Free. Controlling system DNS requires a one-time setup via Shizuku or ADB; the NextDNS part requires an account. The normal variant queries GitHub at launch, the FOSS one does not.

## What it is not
Neither a VPN, nor a local blocker, nor DNS over HTTPS. No connection with NextDNS as a company.

## Alternatives
- AdAway: more customisable local filtering.
- BlockAds: filtering through a local VPN.
- RethinkDNS: for NextDNS over DoH.

## For you
Watch as a personal privacy utility if you use NextDNS; no professional contribution in data.
