# mit-pdos/xv6-public

> **Teaching reimplementation** of Unix version 6 for x86, supporting an MIT course.

## The problem
Real kernels are too vast to learn how a system works.

## What it actually does
Small kernel in C and assembly: processes, virtual memory, file system, drivers.
The boot loader launches main.c; user programs go through system calls.
Runs on multiprocessor x86, via QEMU.

## How it is wired
```mermaid
flowchart TD
  BA["bootasm.S"] --> BM["bootmain.c"]
  BM --> MA["main.c"]
  MA --> PR["proc.c"]
  MA --> VM["vm.c"]
  SH["sh.c"] --> SY["syscall.c"]
  SY --> FS["fs.c"]
  FS --> IDE["ide.c"]
```

## Trying it
```bash
make
make qemu
```
Outside x86 ELF: `make TOOLPREFIX=i386-jos-elf-` with a cross-compiler.

## Cost and gotchas
Free; you need gcc and QEMU. The x86 version is no longer maintained.

## What it is not
Not a system usable in production; bug reports are no longer handled.

## Alternatives
mit-pdos/xv6-riscv: the RISC-V version, maintained, to be preferred.

## For you
Ignore this abandoned repository: to learn systems, take the RISC-V version.
