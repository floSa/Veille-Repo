# dikeckaan/mu300-linux

> **Linux installer** for ZTE 5G pocket routers, turned into small servers.

## The problem
These routers hold a 5G modem, storage and Wi-Fi, but stay locked under Android.
An equivalent assembled around a Raspberry Pi is bulky.

## What it actually does
It installs Ubuntu or OpenWrt alongside Android, with SSH, hotspot, Bluetooth, GPU and modem.
Three kernels are offered, Docker is ready under Ubuntu and repeated boot failure brings you back to Android.
`uninstall.sh` puts everything back.

## How it is wired
```mermaid
flowchart TD
  KER["kernel/build-all.sh"] --> BOOT["build-boot-image.py"]
  BOOT --> INS["install.sh"]
  OW["openwrt/build-rootfs.sh"] --> INS
  UBU["rootfs/assemble.sh"] --> INS
  GUI["gui/mu300-gui.py"] --> INS
  TST["tests/"] --> INS
```

## Trying it
```bash
tools/backup-device.sh
./install.sh --check
./install.sh
```

## Cost and gotchas
You need the device, rooted beforehand, and a computer with `adb`. Risk of bricking or wiping, especially on the 32 GB model. Default passwords come back after a physical reset.

## What it is not
Neither a product nor a rooting tool. No display output, and only about 1.4 GB of RAM.

## Alternatives
None cited as an alternative; kanoqwq's work is credited as a contribution.

## For you
Watch it if you want a mobile compute or 5G collection node, but the memory rules out serious local models.
