# asterinas/asterinas

> **Rust kernel** compatible with Linux, designed for memory safety, still maturing.

## The problem
The Linux kernel in C keeps memory flaws, and the gradual integration of Rust remains constrained.

## What it actually does
"Framekernel" architecture: the `unsafe` code is confined within OSTD, the rest of the kernel is in safe Rust.
Supports more than 240 Linux system calls and four architectures.
The OSDK tool builds, launches and tests kernels.
An experimental Asterinas NixOS distribution is provided.

## How it is wired
```mermaid
flowchart TD
  CORE["kernel/core"] --> OSTD["ostd/src"]
  COMPS["kernel/comps"] --> OSTD
  OSDK["osdk/src"] --> OSTD
  DIST["distro NixOS"] --> CORE
  TEST["test/initramfs"] --> CORE
  BOOK["book/src"] --> CORE
```

## Trying it
```bash
git clone https://github.com/asterinas/asterinas
docker run -it --privileged --network=host -v /dev:/dev -v $(pwd)/asterinas:/root/asterinas asterinas/dev:0.19.0-20261012
make kernel
make run_kernel
```

## Cost and gotchas
Free, under MPL-2.0. You need an x86-64 or ARM64 Linux and Docker run in privileged mode. The 2026 priority targets x86-64 virtual machines.

## What it is not
It is not a production-ready replacement for Linux. It is not an official NixOS project.

## Alternatives
No alternative named with its repository in the README, which compares itself to Linux and to Rust for Linux.

## For you
Watch from a distance: confidential machines could one day matter for sensitive inference, but nothing is usable today.
