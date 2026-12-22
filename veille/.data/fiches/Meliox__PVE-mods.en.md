# Meliox/PVE-mods

> **Modifications to the Proxmox VE web interface**, for server owners, mostly home servers.

## The problem
The Proxmox interface does not show temperatures, fans or UPS units, and keeps reminding you that there is no subscription.

## What it actually does
A Debian package applies patches to the interface: CPU, disk, GPU and UPS sensor readings in the node summary, and removal of the subscription screen. A wizard picks the modules; the patches are reverted before updating.

## How it is wired
```mermaid
flowchart TD
  A["install.sh"] --> B["pve-mods.postinst"]
  B --> C["pve-mods-configure"]
  C --> D["apply-patches.sh"]
  D --> E["node_info"]
  D --> F["nag_screen"]
  E --> G["pvemanagerlib.js"]
  H["revert-patches.sh"] --> G
```

## Trying it
```bash
curl -sL https://raw.githubusercontent.com/Meliox/PVE-mods/refs/heads/main/install.sh | bash
pve-mods-configure
apt-get remove pve-mods
```

## Cost and gotchas
PVE 9.0 or later, running as `root` a script pulled from the internet: read it first. A Proxmox update can overwrite the files, and a reverse proxy can serve the old cache. Version 2 is in beta.

## What it is not
Not an official extension nor a monitoring system with history. Multi-node is not tested.

## Alternatives
None mentioned in the README.

## For you
Skip it: convenience for a home server, at the price of patching system files.
