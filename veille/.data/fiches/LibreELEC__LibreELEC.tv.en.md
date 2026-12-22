# LibreELEC/LibreELEC.tv

> **Minimal Linux distribution dedicated to Kodi, for media boxes and mini PCs.**

## The problem
A general-purpose system is too heavy for a simple media player.
It demands needless upkeep.

## What it actually does
The repository contains the distribution's build system.
It picks a hardware target (Amlogic, Raspberry Pi, Rockchip) and assembles kernel, Kodi and utilities.
Add-ons are packaged separately.

## How it is wired
```mermaid
flowchart TD
  mk["Makefile"] --> sc["scripts/"]
  sc --> cf["config/"]
  mk --> di["distributions/LibreELEC"]
  di --> pr["projects/"]
  pr --> kodi["packages/mediacenter"]
  pr --> kern["packages/linux"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free; you need supported hardware.
The README announces GPLv2, but GitHub detects no licence, and the upstream packages have their own.

## What it is not
It is not a general-purpose Linux.
It is not Kodi itself.

## Alternatives
The README cites OpenELEC, of which the project is a fork, without recommending it.

## For you
Skip for work: it is a living-room system, with no role in a data or AI pipeline.
