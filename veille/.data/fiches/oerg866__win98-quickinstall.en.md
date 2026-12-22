# oerg866/win98-quickinstall

> **Linux-based installer** that deploys preconfigured Windows 98 and ME images in a few seconds.

## The problem
Installing Windows 9x on retro or modern hardware takes a long time and requires patches and drivers by hand.
Many machines cannot boot from USB.

## What it actually does
`sysprep` starts from an already working installation, removes hardware detection and compresses it in the MercyPak format.
A mini Linux writes the image to disk in a single pass, then Windows redetects the hardware with a large driver library. Boot from CD, USB, floppy or DOS.

## How it is wired
```mermaid
flowchart TD
  SP["sysprep.py"] --> MP["mercypak.py"]
  MP --> ISO["makeiso.py"]
  BS["build.sh"] --> ISO
  ISO --> MAIN["installer/main.c"]
  MAIN --> DISK["install_disk.c"]
```

## Trying it
```bash
sudo dd if=win98qi_v0.9.6_ALL_usb.img of=/dev/sdc bs=1M status=progress
```

## Cost and gotchas
No licence declared, and you must hold rights to Windows.
`dd` and the F9 key destroy data: check the target disk.

## What it is not
It is not a Microsoft product or software approved by Microsoft.
Building your own images remains complex work, and UEFI is highly experimental.

## Alternatives
Not documented: the README only cites nLite to compare the method.

## For you
Skip for a data profile, as it is a retro-computing tool unrelated to AI; the format read only once sequentially is a curious trick.
