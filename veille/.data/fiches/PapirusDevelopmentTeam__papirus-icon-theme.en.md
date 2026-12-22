# PapirusDevelopmentTeam/papirus-icon-theme

> **SVG icon theme for Linux desktops, in base, dark and light versions.**

## The problem
Linux desktops mix icons of disparate origins and styles.

## What it actually does
Provides a large SVG icon set based on Paper, with support for KDE colours, folder colours and tray icons via Hardcode-Tray. Distributed in many distributions.

## How it is wired
```mermaid
flowchart TD
  work["tools/work"] --> clean["_clean_attrs.sed"]
  clean --> base["Papirus"]
  base --> dark["Papirus-Dark"]
  base --> mk["Makefile"]
  dark --> mk
  mk --> sys["Dossier d'icônes"]
  inst["install.sh"] --> sys
```

## Trying it
```bash
sudo add-apt-repository ppa:papirus/papirus
sudo apt-get update
sudo apt-get install papirus-icon-theme
```

## Cost and gotchas
Free, GPL-3.0. The alternative install script runs directly from the network. Some applications force their own icons and need a fix.

## What it is not
Not a complete desktop theme, and not supported for Windows applications via Wine.

## Alternatives
- Paper Icon Set: the set it is derived from.

## For you
Skip in your watch: purely a matter of workstation appearance.
