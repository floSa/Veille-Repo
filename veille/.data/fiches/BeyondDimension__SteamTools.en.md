# BeyondDimension/SteamTools

> **Toolbox** for Steam gamers: accounts, library, two-factor codes and network access.

## The problem
Switching accounts, managing the library and authentication codes goes through several tools.
Access to some gaming sites is slow.

## What it actually does
Local reverse proxy based on YARP for access to gaming sites, with script injection.
Switches between Steam, Epic and Uplay accounts, manages the library and cloud saves.
Centralizes TOTP and HOTP tokens, simulates running games and unlocks achievements.

## How it is wired
```mermaid
flowchart TD
  U["MainView.axaml.cs"] --> A["AcceleratorPage"]
  A --> B["BackendAcceleratorServiceImpl"]
  B --> P["ReverseProxy/Program.cs"]
  P --> C["CertificateManagerImpl"]
  P --> S["ScriptManager.cs"]
  U --> T["Authenticator repository"]
```

## Trying it
No command documented: install through Steam, the Microsoft Store or the GitHub releases.

## Cost and gotchas
The proxy manages a certificate and intercepts traffic; authentication tokens are also stored in it.
Unlocking achievements or simulating games may break Steam's rules. Steam required for most of it.

## What it is not
Not a VPN nor an official Valve tool.
Automatic card collection is marked as under development.

## Alternatives
- ArchiSteamFarm: card collection, which the project used to integrate.

## For you
Skip it: a gaming tool, unrelated to data or MLOps.
