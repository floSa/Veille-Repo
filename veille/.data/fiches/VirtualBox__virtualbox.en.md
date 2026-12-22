# VirtualBox/virtualbox

> **Oracle's full virtualisation**, to run several systems on a single machine.

## The problem
Testing software on another system otherwise requires a second machine.

## What it actually does
Virtualises x86_64 hardware, and macOS on Arm since version 7.1, with a graphical interface and configurable networking. Runs on Linux, Windows, macOS and Solaris.

## How it is wired
```mermaid
flowchart TD
  CF["configure.py"] --> MK["Makefile.kmk"]
  MK --> V["src/VBox/"]
  L["src/libs/"] --> V
  I["include/iprt/"] --> V
  V --> D["debian/"]
  M["doc/manual/"] --> D
```

## Trying it
No command documented: the README points to the build instructions page and the user guide.

## Cost and gotchas
Free under GPL-3.0 for this repository. Building has many dependencies. Oracle support is reserved for contract customers. 521 open issues.

## What it is not
Not a container engine. The README does not cover GPU passthrough or accelerated computing.

## Alternatives
No alternative named in the README.

## For you
Worth watching: useful to isolate a trial or reproduce another system, but a container is enough for most MLOps work.
