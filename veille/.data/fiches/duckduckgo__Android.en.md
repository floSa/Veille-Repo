# duckduckgo/Android

> **Code of the DuckDuckGo Android browser** and its privacy protections.

## The problem
Browsers and mobile apps let trackers follow the user.

## What it actually does
A browser with managed web storage, tracking protection through a local VPN, access to Duck.ai, a personal data removal scan and subscription features.

## How it is wired
```mermaid
flowchart TD
  U["utilisateur"] --> W["sessions WebView"]
  UI["contrôles d'applications"] --> VM["état de protection"]
  H["pont JS Duck.ai"] --> ST["stockage Duck.ai"]
  PS["service de scan PIR"] --> PJ["exécuteur PIR"]
  C["API du contrôleur VPN"] --> SV["contrôleur VPN"]
```

## Trying it
```bash
git clone --recursive https://github.com/duckduckgo/android.git
git submodule update --init
```

## Cost and gotchas
Submodules are mandatory and an Android toolchain is needed to build (not detailed). Some features require a subscription.

## What it is not
Not a turnkey reusable library. The diagram only shows part of the subsystems.

## Alternatives
No alternative named in the README.

## For you
Skip it as a work tool: only interesting for studying a large modular Kotlin application.
