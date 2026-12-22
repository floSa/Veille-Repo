# ZenPrivacy/zen-desktop

> **System-wide ad and tracker blocker**, for Windows, macOS and Linux.

## The problem
Browser extensions do not block trackers in applications and the system.

## What it actually does
Sets up a local proxy that intercepts HTTP and HTTPS from all applications.
Applies hosts and EasyList-type lists.
Injects CSS and scriptlets.
Shows the history of blocked requests and the rule responsible.

## How it is wired
```mermaid
flowchart TD
  UI["frontend/src/App.tsx"] --> BRG["internal/app"]
  BRG --> PX["internal/proxy"]
  PX --> CERT["internal/certgen"]
  STORE["filterliststore"] --> NR["networkrules"]
  PX --> NR
  PX --> AS["internal/asset"]
```

## Trying it
```bash
winget install ZenPrivacy.ZenDesktop
brew install --cask zen-privacy
curl -fsSL https://raw.githubusercontent.com/irbis-sh/zen-desktop/master/install.sh | sh
```

## Cost and gotchas
Installs a local root certificate to intercept HTTPS: weigh that first.
Automatic proxy configuration on Linux is limited to GNOME and KDE.

## What it is not
Not a VPN nor an antivirus.
Read the script before piping it to `sh`.

## Alternatives
No alternative named in the README.

## For you
Watch it: interesting for your machine, but an HTTPS proxy can disrupt API calls and requires trust.
