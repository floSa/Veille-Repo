# Yuzhii0718/bl-mt798x-dhcpd

> **Modified U-Boot and ATF for MediaTek mt798x routers, with DHCP and a web recovery interface.**

## The problem
Recovering a router after a failed flash often requires a serial cable and a manually configured network.
The original bootloader offers few backup tools.

## What it actually does
`Makefile` and `menuconfig` drive the build of the FIP, BL2 and GPT tables, board by board.
The recovery interface backs up the flash, updates the firmware, manages the environment and UBI volumes.
Optional overclocking profiles exist for mt7981 and mt7986. GitHub Actions can compile instead of the local machine.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile et Kconfig"] --> BS["build.sh - FIP"]
  MK --> CA["compile_atf.sh - BL2"]
  MK --> GG["generate_gpt.sh"]
  BS --> UB["uboot-mtk-20250711"]
  CA --> ATF["atf-20250711"]
  GG --> MGPT["mt798x_gpt"]
  BS --> OUT["output - binaires"]
  CA --> OUT
```

## Trying it
```bash
sudo apt install gcc-aarch64-linux-gnu build-essential flex bison libssl-dev device-tree-compiler qemu-user-static nodejs npm
make menuconfig
make
```

## Cost and gotchas
A badly flashed bootloader can leave the router unusable; back up the whole flash first.
GPT generation requires Python 2.7, and overclocking is flagged as very risky.

## What it is not
Not router firmware: OpenWrt or ImmortalWrt still have to be installed.
Not compatible with all hardware; the MTMIPS part is reserved for testing.

## Alternatives
uboot-mt7621-dhcpd: recommended by the README for mt7621 devices.

## For you
Skip it unless you own an mt798x router: this is embedded networking, unrelated to data or MLOps.
