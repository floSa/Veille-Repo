# pop-os/iso

> Tools for building the ISO images of the Pop!_OS distribution.

## The problem
Producing a reproducible installation image involves bootstrapping, packages, bootloader and signing.

## What it actually does
A Makefile bootstraps an Ubuntu then configures it in a chroot.
Germinate selects the packages, then the ISO is assembled with GRUB and the EFI shim.
QEMU lets you test it in BIOS or UEFI.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> UBU["mk/ubuntu.mk"]
  UBU --> CHR["mk/chroot.mk"]
  CHR --> SCH["scripts/chroot.sh"]
  CHR --> GER["mk/germinate.mk"]
  GER --> ISO["mk/iso.mk"]
  ISO --> QEM["mk/qemu.mk"]
```

## Trying it
```bash
gpg --recv-keys 204DD8AEC33A7AFF
./deps.sh
make
make qemu_uefi
```

## Cost and gotchas
At least 40 GiB free; you have to generate and publish your own GPG key.

## What it is not
It is not a generic distribution-building tool, and the README still cites version 17.10.

## Alternatives
No alternative named in the README.

## For you
Skip it: system ISO building, unrelated to MLOps unless you need custom images.
