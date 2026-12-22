# freebsd/freebsd-ports

> **The build recipes for third-party software on FreeBSD.**

## The problem
Compiling and installing third-party software by hand on FreeBSD is repetitive and fragile.

## What it actually does
Sorts thousands of ports by category.
Each port provides its recipe, checksums and description.
`make search` finds a port by name or keyword.
A web interface exists at ports.FreeBSD.org.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> D["devel"]
  MK --> W["www"]
  MK --> N["net"]
  D --> P["port : Makefile, distinfo, pkg-descr"]
  W --> P
  N --> P
  U["UPDATING et MOVED"] --> P
```

## Trying it
```bash
make search name=""
make search key=""
make search name="gtk*"
```

## Cost and gotchas
The tree grows a lot with use: remember to `make clean` and purge `distfiles`.

## What it is not
It is not the FreeBSD system itself, nor a binary package manager.

## Alternatives
None named in the README.

## For you
Skip it unless you run a FreeBSD server, since data and AI stacks mostly run on Linux.
