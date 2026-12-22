# kaansenol5/VibeOS

> **Hobby ARM64 operating system**, written with Claude Code, for those curious about low-level work.

## The problem
Measuring how far a coding agent can go on a complete system project requires a concrete example, with its history.

## What it actually does
Home-grown kernel with multitasking, FAT32, TCP/IP stack and TLS 1.2. Graphical desktop, browser, terminal, editor, TCC, MicroPython and DOOM. Runs on QEMU and Raspberry Pi Zero 2W. The 64 development sessions are logged.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile et linker.ld"] --> BOOT["boot/boot.S"]
  BOOT --> KER["kernel/"]
  KER --> HAL["kernel/hal/"]
  KER --> LIBC["kernel/libc/"]
  LIBC --> ULIB["user/lib/"]
  ULIB --> UBIN["user/bin/"]
  UBIN --> MPY["micropython/"]
```

## Trying it
```bash
brew install aarch64-elf-gcc qemu
make disk
make run
```

## Cost and gotchas
You need `aarch64-elf-gcc` and QEMU. The build may fail without cloning TLSe into `vendor/`. `doom1.wad` is not provided. `make install` partitions the target SD card: check the disk.

## What it is not
Not a system for real use: the author says not everything works and some parts are untested. No networking or audio on the Pi. Third-party code keeps its licences (GPL-2.0, LGPL-2.1).

## Alternatives
No alternative named in the README.

## For you
Watch it for the session logs: it is a field report on agent-assisted development, not a tool to integrate.
