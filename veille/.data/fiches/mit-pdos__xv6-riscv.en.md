# mit-pdos/xv6-riscv

> **Teaching Unix system** on RISC-V, supporting MIT course 6.1810.

## The problem
Real kernels are too big to learn how an operating system works.

## What it actually does
Reimplements Unix V6 in ANSI C for multiprocessor RISC-V.
Covers system calls, processes, virtual memory, files, logging and virtio disk.
Provides a shell and a few programs.
The authors favor clarity over new features.

## How it is wired
```mermaid
flowchart TD
  sh["user/sh.c"] --> sys["syscall.c"]
  trap["trap.c"] --> sys
  sys --> proc["proc.c"]
  proc --> vm["vm.c"]
  sys --> fs["fs.c"]
  fs --> log["log.c"]
  fs --> disk["virtio_disk.c"]
```

## Trying it
```bash
make qemu
```

## Cost and gotchas
Free. You need the RISC-V newlib toolchain and qemu for riscv64.

## What it is not
Not a system to use in production.
Not a complete course: the resources are on the 6.1810 site.

## Alternatives
None cited in the README.

## For you
Ignore for day-to-day work; pick it up only to study operating systems through code.
