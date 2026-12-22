# KernelSU-Next/KernelSU-Next

> **Root rights management** at the Android kernel level, for advanced users of their own devices.

## The problem
Finely controlling which applications get root rights on Android is difficult from userspace alone.

## What it actually does
Manages `su` in the kernel (4.4 to 6.18, arm64 and x86_64), with per-application profiles, modules that do not modify the system, backup and blocking of modules deemed suspicious. A manager application drives a Rust daemon.

## How it is wired
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> N["Natives.kt"]
  N --> J["jni.cc"]
  D["ksud main.rs"] --> MO["module.rs"]
  D --> PR["profile.rs"]
  SC["supercall.c"] --> AL["allowlist.c"]
  H["syscall hooks"] --> AL
  D --> SE["selinux.c"]
```

## Trying it
No command documented in the README: see the installation guide on the site.

## Cost and gotchas
Requires flashing a kernel or loading a module; risk of breakage. Recent x86_64 kernels can cause a kernel panic.

## What it is not
Not an application to install without preparation. Root weakens the device's security and can block applications.

## Alternatives
- KernelSU: the original project this one derives from.
- Magisk: source of inspiration for the root implementation.

## For you
Skip: low-level Android modification, outside the data and MLOps scope.
