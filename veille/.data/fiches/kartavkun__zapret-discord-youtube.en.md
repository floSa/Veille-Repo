# kartavkun/zapret-discord-youtube

> **Installation scripts** for zapret on Linux to restore blocked Discord and YouTube.

## The problem
Some internet providers filter certain services by packet inspection, and configuring zapret by hand is arduous.

## What it actually does
A script detects the distribution, installs zapret and offers ready-made configurations with domain and address lists. Menus add domains, test strategies and roll back. NixOS module provided.

## How it is wired
```mermaid
flowchart TD
  SU["setup.sh"] --> IN["install.sh"]
  IN --> CB["configs/config.base"]
  CB --> GE["configs/general"]
  GE --> LG["list-general.txt"]
  GE --> IP["ipset-all.txt"]
  UZ["utils-zapret.sh"] --> TS["test-zapret.lua"]
  NX["nixos/module.nix"] --> CB
```

## Trying it
```bash
bash <(curl -s https://raw.githubusercontent.com/kartavkun/zapret-discord-youtube/main/setup.sh)
```

## Cost and gotchas
Free. The script runs from the Internet with root privileges: read it first. Strategies stop working when the filtering evolves. Legality varies by country.

## What it is not
Neither a VPN nor an anonymity tool: it changes the shape of the traffic. It does not handle Windows.

## Alternatives
- bol-van/zapret: the original tool, for Linux questions.
- Flowseal: the Windows version.

## For you
Skip outside a censored network: useful for an affected individual, not for a data project.
