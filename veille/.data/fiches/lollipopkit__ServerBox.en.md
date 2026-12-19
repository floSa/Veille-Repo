# lollipopkit/ServerBox

> Flutter and Rust app for monitoring and administering Linux, Unix and Windows servers.

## The problem
Tracking the state of several servers and opening a terminal or file manager from a phone or workstation requires several separate tools.

## What it actually does
Live CPU, memory, disk, network and GPU charts. SSH or Mosh terminal, SFTP, Docker and Podman, Proxmox and libvirt virtual machines. A built-in AI agent and an MCP server let an external client reach the managed servers. An optional daemon, the Monitor, provides push alerts, widgets and history while the app is closed.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  APP["Application Flutter + Rust"] -->|SSH / Mosh| SRV["Serveurs"]
  APP -->|HTTP| MON["ServerBox Monitor"]
  MON --> SRV
  MON --> ALR["Alertes, widgets, web panel"]
  APP --> AG["Agent IA + serveur MCP"]
```

## Trying it
```bash
brew install --cask server-box
winget install lollipopkit.serverbox
npx skills add lollipopkit/ServerBox
```

## Cost and gotchas
Free. The Monitor must be installed on each server for alerts and widgets. The GitHub iOS builds are unsigned. The AI agent sends prompts to the model provider you choose (secrets masked before sending, according to the README).

## What it is not
It is not an observability platform at fleet scale: it is a personal client. AGPL license: check it before any redistribution.

## Alternatives
No alternative named in the README.

## For you
Worth watching: handy for keeping an eye on a few training or inference machines from a phone, but it is not an MLOps tool.
