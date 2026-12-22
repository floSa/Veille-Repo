# memtest86plus/memtest86plus

> Standalone memory **tester**, booted without an operating system, to diagnose a machine.

## The problem
A faulty memory module causes crashes and corruption, which BIOS tests detect poorly.

## What it actually does
Boots via BIOS, UEFI or a bootloader on x86, AArch64 and LoongArch64, runs test patterns over nearly all the RAM using several cores, and displays the failing addresses, exportable for badram, memmap or Windows.

## How it is wired
```mermaid
flowchart TD
  H["boot/x86/header.S"] --> M["app/main.c"]
  E["boot/efisetup.c"] --> M
  M --> SMP["system/smp.c"]
  M --> PM["system/pmem.c"]
  M --> T["tests/tests.c"]
  M --> R["app/reports.c"]
  R --> B["app/badram.c"]
```

## Trying it
```bash
cd build/x86_64
make
make iso
```
Binaries are also available on memtest.org.

## Cost and gotchas
The ISO is written directly to the USB stick (`dd` style), which erases its contents. With Secure Boot, you have to add the certificate to the firmware.

## What it is not
Not a full PC diagnostic: an error can come from the CPU or the motherboard, and the test runs endlessly.

## Alternatives
PCMemTest and MemTest-86 are the ancestors; the README does not present them as alternatives.

## For you
Adopt it: before blaming an unstable training run or pipeline on a local workstation, one pass validates the RAM.
