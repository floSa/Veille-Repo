# bobsupra/NuvioTVOS

> **Apple TV media player** for browsing catalogs and playing configured sources.

## The problem
On Apple TV, playing your own sources with certain audio and video formats often means paid, proprietary players.

## What it actually does
SwiftUI application in beta with catalogs, library, synced profiles and Trakt or Simkl tracking. Playback goes through AetherEngine, with MPVKit as fallback. Sources come from extensions the user configures.

## How it is wired
```mermaid
flowchart TD
  shell["NuvioTVApp.swift"] --> home["Accueil et catalogues"]
  addons["Sources des extensions"] --> resolve["Résolution de flux"]
  home --> details["Fiche de contenu"]
  details --> resolve
  resolve --> engine["AetherEngine ou MPVKit"]
  auth["AuthConfig.swift : Supabase"] --> home
```

## Trying it
```bash
mise install
cd tvosApp
tuist generate
```

## Cost and gotchas
The IPA must be signed and sideloaded; building requires macOS and Xcode. The release notes mention telemetry, with no detail in the README.

## What it is not
It is not a streaming service: no content is hosted or provided, and the legality of sources is the user's responsibility.

## Alternatives
No alternative repository named; the README only compares it with the proprietary application Infuse.

## For you
Skip: an Apple TV hobby, in beta, bringing nothing to data or AI work.
