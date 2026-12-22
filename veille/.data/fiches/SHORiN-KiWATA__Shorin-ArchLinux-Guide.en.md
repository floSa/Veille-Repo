# SHORiN-KiWATA/Shorin-ArchLinux-Guide

> **Guide in Chinese** to adopting Linux day to day, especially Arch, aimed at beginners.

## The problem
According to the author, Chinese documentation on desktop Linux is dated and thin.

## What it actually does
Covers choosing a distribution, installing Arch, Linux Mint and CachyOS.
Deals with desktops, graphics drivers, snapshots, virtual machines, GPU passthrough and games.
Includes a chapter on using AI and a configuration script.

## How it is wired
```mermaid
flowchart TD
  H["wiki/Home.md"] --> P["préparation de l'installation"]
  P --> A["安装ArchLinux.md"]
  A --> DE["Niri, KDE ou GNOME"]
  DE --> O["性能优化.md et 玩游戏.md"]
  H --> M["linuxmint"]
  H --> C["cachyos"]
```

## Trying it
No command in the README. Read the chapters in order.

## Cost and gotchas
Free. Reading in Chinese, and most paths assume an existing Windows for dual booting.

## What it is not
It is not a server guide, but a desktop one. It is personal experience feedback, not the official documentation.
CC-BY-SA-4.0 licence.

## Alternatives
None named as a replacement, apart from the Arch Wiki mentioned in the acknowledgements.

## For you
Skip, unless you read Chinese and are looking for a GPU passthrough recipe.
