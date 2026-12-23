# Flowseal/zapret-discord-youtube

> **Windows scripts** applying zapret strategies to restore filtered Discord and YouTube.

## The problem
Some internet providers filter or throttle Discord and YouTube through deep packet inspection (DPI).
Configuring the zapret engine by hand requires knowing its parameters.

## What it actually does
`general*.bat` files launch `winws.exe`, which acts on traffic through the WinDivert driver.
`service.bat` installs a strategy as a Windows service, manages domain and IP lists, and runs diagnostics and tests.
Several strategies are provided: you have to try them until you find one that works.

## How it is wired
```mermaid
flowchart TD
  U((Utilisateur)) --> S[service.bat]
  U --> G[general.bat]
  S --> G
  G --> W[winws.exe]
  W --> D[WinDivert64.sys]
  L[lists/ipset-all.txt] --> W
  S --> T[utils/targets.txt]
```

## Trying it
The README describes a use without the command line: download the release, unzip it into a path without special characters, then run the manager.
```bash
service.bat
```

## Cost and gotchas
Free, Windows only. Installs a driver and a service, and antivirus or anti-cheat software may react to WinDivert.
Strategies sometimes stop working. The legality of circumvention depends on the country.

## What it is not
Not a VPN: it anonymizes nothing and does not change the IP address.
Not a guaranteed solution, and it does not fix services that block a country themselves.
The documentation is in Russian.

## Alternatives
- bol-van/zapret-win-bundle: the original engine, for those who want to compose their own settings.

## For you
Skip: it is a network filtering workaround on Windows, unrelated to data, AI or MLOps work.
