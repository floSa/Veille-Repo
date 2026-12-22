# ps2homebrew/Open-PS2-Loader

> **Game and application loader** for PS2 and backward-compatible PS3, from external media.

## The problem
The PS2 optical drive is aging and discs get damaged.
You need to be able to launch your games from a USB stick, a network share or a hard drive.

## What it actually does
Loads ISO or ZSO games from USB, SD card (MX4SIO), iLink, SMBv1 or hard drive.
Handles virtual memory cards, PS2RD cheat codes, themes and controller emulation depending on the variant.
An NBD server exposes the console's disk to the PC.
`ziso.py` compresses images to the ZSO format.

## How it is wired
```mermaid
flowchart TD
  opl["src/opl.c"] --> gui["src/gui.c"]
  opl --> sup["src/bdmsupport.c"]
  sup --> core["ee_core/src/main.c"]
  core --> sys["ee_core/src/syshook.c"]
  core --> cdvd["modules/iopcore/cdvdman"]
  cdvd --> smb["modules/network/smbinit"]
  core --> mc["modules/mcemu"]
```

## Trying it
```bash
pip install lz4
python ziso.py -c 2 "input.iso" "output.zso"
nbd-client -l 192.168.1.45
```

## Cost and gotchas
A PS2, or a backward-compatible PS3 (COK-001 and COK-002 boards), and an entry point to launch OPL.
Fragmented games can freeze the screen; on FAT32, more than 4 GB requires the USBExtreme format. AFL-3.0 license.

## What it is not
Not an emulator: it runs on the console itself.
SMB is limited to version 1 of the protocol, and the stable version's NBD server has reported bugs.

## Alternatives
- RiptOPL: a fork that relies heavily on LLM tools to speed up development.

## For you
Skip it for a data / AI / MLOps profile: this is console homebrew, unrelated to your job.
