# TrackerControl/tracker-control-android

> **Android app** that shows and blocks the trackers in other apps, without root.

## The problem
Data collection by mobile apps is invisible to their users.

## What it actually does
Uses a local VPN to analyse traffic through DNS, without intercepting SSL.
Identifies recipient companies from tracker lists and detects embedded libraries.
Three-level blocking, CSV export, GDPR requests, optional WireGuard routing.

## How it is wired
```mermaid
flowchart TD
  APP["app/src"] --> NAT["app/CMakeLists.txt natif"]
  NAT --> RS["wgbridge-rs/src"]
  RS --> DNS["wgbridge-rs/tc-dns"]
  GR["app/build.gradle"] --> APP
  SC["scripts/build_and_sign.sh"] --> GR
  FL["fastlane/metadata"] --> APP
```

## Trying it
```bash
./scripts/setup_rust_android.sh
```
Otherwise, install from F-Droid, GitHub or Google Play.

## Cost and gotchas
Free. The Play Store version is reduced to the minimal blocking mode. Apps must be running to be analysed.
Peter Lowe's list forbids commercial use.

## What it is not
It is not total protection, and the analysis can be inaccurate, as the README says.
It does not decrypt the content of exchanges.

## Alternatives
None named in the README as a replacement.

## For you
Worth watching for auditing an app's leaks, with an analysable CSV export.
