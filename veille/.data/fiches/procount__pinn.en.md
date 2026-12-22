# procount/pinn

> **Operating system installer** for Raspberry Pi, an enhanced version of NOOBS, to install several OSes.

## The problem
Flashing an OS onto an SD card requires another computer and complicates multiboot.

## What it actually does
You copy PINN onto a FAT32 card, boot the Pi, then pick one or more systems to install.
Images are downloaded over Ethernet or Wi-Fi, or read from a USB stick.
Buildroot builds a mini-system that carries the Qt interface from `recovery/`.

## How it is wired
```mermaid
flowchart TD
  build["BUILDME.sh"] --> br["buildroot/"]
  br --> rec["recovery/ interface Qt"]
  rec --> wpa["recovery/wpa_supplicant/"]
  sd["sdcontent/"] --> rec
  cy["cypress3/ config dsi hdmi"] --> br
```

## Trying it
No documented command: extract `pinn-lite.zip` (from SourceForge) onto a FAT32-formatted SD card.

## Cost and gotchas
Free; you need a Raspberry Pi and a network connection, since no OS is bundled.
The recovery partition is shrunk on first boot, which is normal.

## What it is not
It is not official NOOBS.
It is not a usable operating system in itself.

## Alternatives
No alternative named in the README, apart from NOOBS from which it derives.

## For you
Skip it: a Raspberry Pi tinkering tool, useful only for a personal multi-OS test bench.
