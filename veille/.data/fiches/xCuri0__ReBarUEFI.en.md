# xCuri0/ReBarUEFI

> A **UEFI driver** enabling Resizable BAR on motherboards that do not offer it.

## The problem
Without Resizable BAR, some GPUs lose performance, Intel Arc in particular.

## What it actually does
A DXE module added to the firmware replaces a PCI allocation function to set the BAR size.
`ReBarState` writes the desired size to NVRAM.
UEFIPatch patches lift firmware limits.

## How it is wired
```mermaid
flowchart TD
  S["ReBarState.cpp"] --> R["ReBar.c"]
  I["ReBarDxe.inf"] --> R
  B["buildffs.py"] --> I
  P["patches.txt"] --> R
  C["CMakeLists.txt"] --> S
```

## Trying it
No command documented: follow the wiki, then run `buildffs.py` in an edk2 tree to compile.

## Cost and gotchas
You have to flash modified firmware: risk of bricking the motherboard.
4G Decoding enabled and CSM disabled are required.

## What it is not
It is not a software setting under Windows.
On Linux, a recent kernel can resize BARs without touching the BIOS.

## Alternatives
- NvStrapsReBar: for NVIDIA Turing GPUs, cited in the README.

## For you
Keep an eye on it only if you equip an old GPU compute workstation; try the Linux route without flashing first.
