# overextended/ox_inventory

> Slot-based inventory system for FiveM role-play servers.

## The problem
Role-play servers need to manage items, weapons, shops and stashes without client-side cheating.

## What it actually does
Stores items by slot with metadata and durability, and replaces the default weapon system.
Manages shops, stashes, crafting and vehicle trunks, with server-side validation and logging.
The interface is a React application.

## How it is wired
```mermaid
flowchart TD
  FM["FiveM"] --> EV["useNuiEvent.ts"]
  EV --> APP["App.tsx"]
  APP --> ST["store/inventory.ts"]
  APP --> UI["components/inventory"]
  UI --> RQ["fetchNui.ts"]
  RQ --> SRV["Serveur d'inventaire"]
```

## Trying it
No documented command: download the `ox_inventory.zip` archive from the latest release.

## Cost and gotchas
You need a FiveM server. Contributions are subject to a licence agreement (CLA).

## What it is not
It is not an inventory reusable outside FiveM.

## Alternatives
No alternative named in the README.

## For you
Skip: a game module, no use in data or AI.
