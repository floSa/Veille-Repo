# qualcomm-linux/kernel

> **Linux kernel tree** tracked by Qualcomm, for driver and hardware developers.

## The problem
A chip maker has to prepare support for its hardware relative to the Linux kernel.

## What it actually does
It is the Linux kernel: hardware management, scheduler, filesystems, networking and drivers.
Programs go through the `include/uapi` interfaces; processor-specific code lives in `arch/`.
The README is the upstream kernel one, with no detail on Qualcomm's additions.

## How it is wired
```mermaid
flowchart TD
  UA["include/uapi"] --> KE["kernel/sched"]
  KE --> FS["fs"]
  KE --> NE["net"]
  FS --> DR["drivers"]
  NE --> DR
  DR --> AR["arch/arm64"]
  MK["Makefile et Kconfig"] --> KE
```

## Trying it
```bash
make htmldocs
```
Building the kernel is described in `Documentation/admin-guide/quickly-build-trimmed-linux.rst`.

## Cost and gotchas
Long compilation and a toolchain to install (see `Documentation/process/changes.rst`).
AI assistants must read `Documentation/process/coding-assistants.rst` before contributing.

## What it is not
Not a ready-to-install distribution.
The difference from the upstream kernel is not documented.

## Alternatives
- kernel.org: the upstream kernel, cited by the README.

## For you
Skip: useful only for kernel development on Qualcomm hardware, not for training or serving models.
