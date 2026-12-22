# MichaIng/DietPi

> **Slimmed-down Debian system** for single-board computers, with menu-driven software installation.

## The problem
Setting up a Raspberry Pi or a similar board to host services means installing, tuning and configuring startup by hand.

## What it actually does
Provides menus: `dietpi-software` installs and configures applications (Docker, K3s, Grafana, Pi-hole, Home Assistant and many others), `dietpi-services` sets their priorities, `dietpi-update` updates without reimaging. `dietpi.txt` automates the whole installation.

## How it is wired
```mermaid
flowchart TD
  TXT["dietpi.txt"] --> FB["dietpi-firstboot.service"]
  FB --> PRE["dietpi/preboot"]
  PRE --> POST["dietpi/postboot"]
  SW["dietpi-software"] --> GL["dietpi-globals"]
  SW --> CNF[".conf/"]
  UP["dietpi-update"] --> PT[".update/patches"]
```

## Trying it
No installation command in the README. After installation: `dietpi-software`, `dietpi-services`, `dietpi-update`.

## Cost and gotchas
Free, but you need the hardware and must flash an image. Bash scripts under GPL-2.0. Installed software keeps its own licenses.

## What it is not
It is not an independent distribution: it is Debian with scripts. Not a fleet orchestrator.

## Alternatives
None named as a replacement; Armbian is among the sources used.

## For you
Interesting for a small home lab (K3s, monitoring, automation), with no effect on your modeling work.
