# CTCaer/hekate

> **Graphical bootloader for the Nintendo Switch, with backup and partitioning tools.**

## The problem
Booting several systems on a modified Switch and backing up its memory requires scattered tools.
A mistake can cost you the console.

## What it actually does
Launches the stock or modified system, Android, Linux or other payloads.
Backs up and restores the eMMC, creates emuMMCs, partitions the SD card.
Exposes the console as USB storage or a gamepad, with the Nyx touch interface.

## How it is wired
```mermaid
flowchart TD
  MAIN["bootloader/main.c"] --> CFG["config.c"]
  MAIN --> HOS["hos/hos.c"]
  MAIN --> L4T["l4t/l4t.c"]
  MAIN --> NYX["nyx_gui/nyx.c"]
  NYX --> PART["gui_tools_partition_manager.c"]
  PART --> SD["bdk/storage/sdmmc.c"]
```

## Trying it
No command documented in the README; configuration is done in `bootloader/hekate_ipl.ini` or from Nyx.

## Cost and gotchas
Assumes a Switch able to load a third-party bootloader, with a risk of bricking or banning.
Modifying the console may breach Nintendo's terms.

## What it is not
Not the exploit that opens up the console, nor a complete alternative firmware.
The README does not address legal aspects.

## Alternatives
None cited in the README.

## For you
Skip it: console tinkering, unrelated to data, AI or MLOps.
