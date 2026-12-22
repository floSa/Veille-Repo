# pfsense/FreeBSD-ports

> **FreeBSD ports collection adapted by pfSense, with its extension packages.**

## The problem
Compiling third-party software for FreeBSD and pfSense requires maintained recipes and patches.
pfSense packages must stay consistent with the ports tree.

## What it actually does
Each port describes how to download, compile and package a piece of software.
The root `Makefile` walks through the categories.
On top come pfSense packages such as pfBlockerNG, ACME and System Patches.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> NET["net/"]
  MK --> SEC["security/"]
  MK --> SYS["sysutils/"]
  NET --> PFB["pfSense-pkg-pfBlockerNG"]
  SEC --> ACME["pfSense-pkg-acme"]
  SYS --> PATCH["pfSense-pkg-System_Patches"]
```

## Trying it
```bash
make search name="gtk*"
make clean
```

## Cost and gotchas
The tree grows a lot with use (`distfiles`, work folders); clean up after building.
The licence is not identified by GitHub.

## What it is not
Not the code of pfSense itself, and not a binary package repository.
The README is the FreeBSD ports one and does not document the pfSense additions.

## Alternatives
None named in the README.

## For you
Skip: this is FreeBSD firewall administration, outside your data and AI field.
