# PartialVolume/shredos.x86_64

> **Small bootable system that permanently wipes disks with nwipe.**

## The problem
Recycling or reselling a machine requires reliable and traceable erasure.

## What it actually does
It boots straight into the nwipe interface, on PCs, servers and Intel Macs.
Several wiping methods, several disks in parallel.
PDF certificates and logs; autonuke, PXE and headless modes.

## How it is wired
```mermaid
flowchart TD
  BM["Support de démarrage"] --> OS["Boot ShredOS"]
  OS --> NW["Interface nwipe"]
  NW --> DR["Disques détectés"]
  NW --> SEL["Choix d'effacement"]
  SEL --> ER["Effacement"]
  ER --> REP["Certificats PDF et journaux"]
```

## Trying it
```bash
sudo dd if=shredos.img of=/dev/sdX bs=4M status=progress conv=fsync
```

## Cost and gotchas
Erasure is irreversible: check every selected disk.
Picking the wrong device with dd overwrites another disk.

## What it is not
Not a recovery tool or a selective file eraser. Firmware erasure of SSDs goes through hdparm or nvme-cli.

## Alternatives
The README cites DBAN, abandoned since 2015, as a predecessor.

## For you
Keep for decommissioning a machine that hosted sensitive data.
