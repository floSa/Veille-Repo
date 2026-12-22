# ReSukiSU/ReSukiSU

> **Solution** for managing root rights at the Android kernel level, derived from KernelSU.

## The problem
A user who wants root rights on their phone has to keep them under control.
Old kernels are poorly served by recent solutions.

## What it actually does
Manages `su` and root access from the kernel, with per-application profiles and modules that do not modify the system.
Offers several hooking modes, including a manual one for kernels 3.4 to 6.18.
The project is renamed BakaSU.

## How it is wired
```mermaid
flowchart TD
  KH["kernel/hook"] --> KF["kernel/feature"]
  KF --> UA["uapi/ksu.h"]
  UA --> KS["userspace/ksud"]
  UA --> KU["userspace/ksuinit"]
  KS --> MA["manager/app"]
```

## Trying it
No command documented. The README points to the integration documentation.

## Cost and gotchas
Free. Official support for GKI 2.0 devices (kernel 5.10 and later); beyond that, compile your own kernel.
Rooting can brick the device, void the warranty and break sensitive applications.

## What it is not
Not an application to install on an unprepared phone.
The SUSFS part is only backported to kernels 4.3 and later.

## Alternatives
- tiann/KernelSU: the upstream project.
- SukiSU-Ultra/SukiSU-Ultra: the source of the fork.
- Magisk: another root tool cited.

## For you
Skip: a low-level Android modification, risky and unrelated to data or ML.
