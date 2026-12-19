# donutbrowser/donutbrowser

> Anti-detection browser with isolated profiles, fingerprints, proxies and a local API, for managing multiple accounts.

## The problem
Websites link accounts coming from the same device, and a ban can take them all down.

## What it actually does
Each profile has its own fingerprint (set by Wayfern, a Chromium fork), its cookies and its proxy or VPN. Checks timezone/language consistency before launch, synchronizes actions across profiles, exposes a local REST API (127.0.0.1:10108) and a CDP endpoint for Playwright, Puppeteer, Selenium; connects to agents through MCP.

## How it is wired
```mermaid
flowchart LR
  U["Application Donut"] --> W["Wayfern : Chromium à empreinte"]
  U --> P["Proxy ou VPN par profil"]
  U --> R["API REST 127.0.0.1:10108"]
  R --> C["Endpoint CDP : Playwright"]
  U --> M["MCP : agents IA"]
  U --> S["Sync optionnelle"]
```

## Trying it
```bash
brew install --cask donut
curl -fsSL https://donutbrowser.com/install.sh | sh
flatpak install --user https://repo.donutbrowser.com/flatpak/com.donutbrowser.DonutBrowser.flatpakref
```

## Cost and gotchas
Profile management is free; browser automation, the remote MCP and the built-in agent require a paid plan. The apt and rpm repositories are not GPG-signed. Intel Mac not supported. AGPL-3.0 license.

## What it is not
Not a free scraping tool: automation is paid. It is used to get around device detection, which may violate some sites' terms of use.

## Alternatives
No alternative named in the README.

## For you
Ignore: the automation useful to a data profile is paid, and the core use (stealth multi-accounting) falls outside data / AI / MLOps work.
