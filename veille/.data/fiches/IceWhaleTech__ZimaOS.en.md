# IceWhaleTech/ZimaOS

> **A NAS system** derived from CasaOS, distributed as images for Zima hardware and x86-64 UEFI PCs.

## The problem
Setting up a home server with reliable updates takes assembly work.
CasaOS installs on an existing system; ZimaOS ships the whole thing.

## What it actually does
A system built with Buildroot, with OTA and offline updates and disk management.
This repository does not contain the system's code: it is used to distribute images and updates.
The `rauc.txt` files point to the versions.
`release-note/` holds the notes translated into some twenty languages.

## How it is wired
```mermaid
flowchart TD
  RM["README.md"] --> RAUC["rauc.txt"]
  RAUC --> PUB["public-test/rauc.txt"]
  FIX["zimaos-fix.sh"] --> RAUC
  RAUC --> N144["release-note/1.4.4/"]
  RAUC --> N150["release-note/1.5.0-beta1/"]
```

## Trying it
```bash
# Aucune commande : télécharger zimaos_XXXXX_installer.img dans Releases,
# l'écrire sur une clé avec Balena Etcher, puis démarrer en UEFI.
```

## Cost and gotchas
Installation erases the chosen disk; UEFI required and Secure Boot disabled.
No license declared in the repository.

## What it is not
Not the ZimaOS source code: this repository publishes evaluation images.
Discussions happen on the forum, not here.

## Alternatives
- CasaOS: the original base, if you want to keep your own system.

## For you
Skip it for work: an opaque NAS OS with no license teaches nothing about data, even if it can serve a homelab.
