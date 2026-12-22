# RixyPow/netzapret

> **Windows application that restores access to throttled services, with a selective VPN.**

## The problem
In Russia, services are slowed or blocked, and a global VPN breaks banks and government portals.

## What it actually does
Combines packet desynchronisation (Zapret 2) and a sing-box tunnel with per-service routing. Includes encrypted DNS, Telegram proxy, diagnostics and an MCP server for AI agents. Interface in Russian.

## How it is wired
```mermaid
flowchart TD
  IN["NetZapret.Installer"] --> GU["NetZapret.Gui"]
  GU --> SU["NetZapret.Supervisor"]
  SU --> ZA["NetZapret.Zapret"]
  SU --> PR["NetZapret.Proxy"]
  SB["NetZapret.Subscriptions"] --> PR
  CF["config/catalog.yaml"] --> ZA
  ZA --> CO["NetZapret.Core"]
```

## Trying it
No documented commands: installer or ZIP archive from the Releases.

## Cost and gotchas
Administrator rights and the WinDivert driver, sometimes flagged by antivirus software. The installer downloads the up-to-date version. Check that the use is legal in your country.

## What it is not
Not a complete VPN: the subscription is still yours to provide. Windows 10 and 11 only.

## Alternatives
- GoodbyeDPI: cited as relying on the same driver.
- bol-van/zapret2: the engine alone, without an interface.

## For you
Skip: its usefulness is tied to Russian censorship, unrelated to data or AI beyond the MCP server.
