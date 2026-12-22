# glpi-project/glpi-agent

> **IT asset inventory and management agent, driven by a GLPI server.**

## The problem
Maintaining the hardware and software inventory of an IT estate by hand is impractical.
Network equipment escapes manual surveys.

## What it actually does
Perl fork of FusionInventory: local inventory, network discovery and inventory via SNMP, deployment, wake-on-LAN.
Sends results to the GLPI server or stays compatible with the FusionInventory plugin.
Windows, macOS and Linux packages.

## How it is wired
```mermaid
flowchart TD
  CLI["bin/glpi-agent"] --> CORE["lib/GLPI/Agent.pm"]
  CFG["etc/*.cfg"] --> CORE
  CORE --> INV["Task/Inventory"]
  CORE --> NET["Task/NetInventory"]
  NET --> SNMP["SNMP.pm"]
  INV --> HTTP["HTTP/Client"]
  HTTP --> SRV["serveur GLPI"]
```

## Trying it
No documented command in the README: download the release packages.

## Cost and gotchas
Free, but useful with a GLPI server to operate.
Many Perl modules and optional tools if installing from source.

## What it is not
Not the GLPI server nor a real-time monitoring solution.

## Alternatives
None named in the README.

## For you
Skip: an IT estate administration tool, not MLOps.
