# WildKernels/Wild_KSU

> Kernel-level **root solution** for Android devices, derived from KernelSU.

## The problem
Obtaining and limiting administrator access on your own Android requires a mechanism built into the kernel.

## What it actually does
The kernel module filters requests according to an allowlist, the Rust daemon `ksud` manages `su`, modules and profiles, and an app serves as manager. Kernels 4.4 to 6.6 are targeted.

## How it is wired
```mermaid
flowchart TD
  app["SuperUser.kt"] --> natives["Natives.kt"]
  natives --> super["kernel/supercalls.c"]
  daemon["ksud src/su.rs"] --> super
  super --> allow["kernel/allowlist.c"]
  hook["lsm_hook.c"] --> compat["sucompat.c"]
```

## Trying it
No command documented in the README, which points to the installation guide.

## Cost and gotchas
Root weakens the device's security. Recent kernels may cause a kernel panic on x86_64. Repository archived.

## What it is not
It is not an app to install on its own: the kernel must include the driver or use a prepared image.

## Alternatives
KernelSU: the project's original base.

## For you
Skip: a risky kernel modification, an archived project unrelated to data.
