# microsoft/WSL2-Linux-Kernel

> **Sources and configuration of the WSL2 Linux kernel**, for those who want to build a custom kernel.

## The problem
The kernel shipped with WSL2 does not necessarily enable the module or option you need.

## What it actually does
Provides the kernel and its `Microsoft/config-wsl` configuration.
You compile, install the modules, headers and `perf`, then a script packages them into a VHDX.
The custom kernel is declared in `.wslconfig`.

## How it is wired
```mermaid
flowchart TD
  KC["Kconfig"] --> MK["Makefile"]
  MK --> ARCH["arch/x86 et arm64"]
  ARCH --> KERN["kernel/"]
  KERN --> DRV["drivers/"]
  TOOLS["tools/perf"] --> UAPI["include/uapi"]
```

## Trying it
```bash
sudo apt install build-essential flex bison dwarves libssl-dev libelf-dev cpio qemu-utils rsync
make menuconfig KCONFIG_CONFIG=Microsoft/config-wsl
make KCONFIG_CONFIG=Microsoft/config-wsl && make INSTALL_MOD_PATH="$PWD/modules" modules_install
```

## Cost and gotchas
Free, but compilation is long and disk-hungry.
A home-made kernel can break WSL; keep a way back to the original kernel.

## What it is not
It is not a Linux distribution nor the WSL product.
Bugs and requests are filed on the microsoft/WSL repository, not here.

## Alternatives
- microsoft/WSL: the place to report a problem before recompiling.

## For you
Worth watching: you may work under WSL2, and this repository is useful the day a kernel module is missing for Docker or a device.
