# linuxkid473/gbos-x86

> **Port of Googlebook OS** to ordinary x86 laptops, from a USB stick or internal disk.

## The problem
This desktop Android system targets Google's hardware and requires instructions absent from older processors.

## What it actually does
Downloads the official recovery image and builds a bootable stick with an adapted kernel.
Emulates the missing instructions in the kernel and replaces the most heavily used libraries.
Works around the services tied to the absent security chip and integrates KernelSU.
Of forty-one machines tried, nineteen work fully.

## How it is wired
```mermaid
flowchart TD
  SH["build.sh"] --> TOO["tools"]
  SH --> KER["kernel"]
  ISA["isa-emu"] --> KER
  TOO --> USB["usb"]
  KER --> USB
  GK["gatekeeper/soft_gk.c"] --> USB
  USB --> INS["usb/installer"]
```

## Trying it
```bash
git clone https://github.com/linuxkid473/gbos-x86 && cd gbos-x86
./build.sh
./build.sh --dry-run
```

## Cost and gotchas
Docker, Python and about 35 GB free; Secure Boot must be disabled. Some instructions remain emulated, hence slow.
Contains modified proprietary Google libraries; SELinux stays permissive, KernelSU grants root.

## What it is not
Not a Google product or a secure system for sensitive data.
Google's on-device AI and OTA updates do not work.

## Alternatives
None named in the README.

## For you
Skip it: risky system tinkering, with no contribution to data or AI work despite documented engineering effort.
