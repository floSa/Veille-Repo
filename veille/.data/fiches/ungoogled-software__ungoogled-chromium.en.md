# ungoogled-software/ungoogled-chromium

> **Chromium browser** stripped of Google services, for those who want control and privacy.

## The problem
Chromium still depends on Google web services and binaries.
The user does not control these exchanges.

## What it actually does
The repository does not contain Chromium: scripts download the sources.
They prune the binaries, replace Google domains, then apply the patches in order.
Safe Browsing is disabled, and many settings are enabled by hand.

## How it is wired
```mermaid
flowchart TD
  CV["chromium_version.txt"] --> DW["utils/downloads.py"]
  DW --> PB["utils/prune_binaries.py"]
  PB --> DM["utils/domain_substitution.py"]
  DM --> PA["utils/patches.py"]
  SE["patches/series"] --> PA
  VP["devutils/validate_patches.py"] --> SE
```

## Trying it
```bash
brew install --cask ungoogled-chromium
```

## Cost and gotchas
Binaries supplied by contributors are not guaranteed authentic.
Building requires the platform-specific repositories (see docs/building.md).

## What it is not
Not a turnkey hardened browser: without Safe Browsing, you lose a protection.
No Google sync and no guarantee of automatic updates.

## Alternatives
- Bromite: reuses patches and targets Android.
- Iridium Browser: another privacy-oriented derivative, a source of patches.

## For you
Skip for work: a personal browser choice, bringing nothing to data or MLOps.
