# ipxe/ipxe

> **Network boot firmware** that extends PXE, for fleet and server administrators.

## The problem
The original PXE is limited.
Booting machines from the web or network storage requires more.

## What it actually does
Boots from HTTP or HTTPS, or from an iSCSI, FCoE or AoE SAN.
Drives boot through scripts, with menus and forms.
Replaces a network card's PXE ROM or is chainloaded from it.

## How it is wired
```mermaid
flowchart TD
  MK["src/Makefile"] --> CO["src/core"]
  AR["src/arch"] --> CO
  CO --> DR["src/drivers"]
  IN["src/include"] --> CO
  TE["src/tests"] --> CO
  CL["contrib/cloud"] --> MK
```

## Trying it
No command documented. Rolling binaries and stable versions can be downloaded.

## Cost and gotchas
Free. Flashing a card's ROM carries a risk: start with chainloading.
GPL license with parts under compatible licenses.

## What it is not
Not a complete deployment system: the boot server and images remain for you to provide.

## Alternatives
None named in the README.

## For you
Worth watching if you administer GPU nodes or bare-metal servers in MLOps, since booting over HTTP simplifies reinstalling them; otherwise of no use.
