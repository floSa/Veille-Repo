# bmax121/APatch

> **Android root solution** by kernel patching, for those who master their device.

## The problem
Obtaining root rights and extending the Android kernel is delicate.
It takes a tool that patches the kernel and manages rights and modules.

## What it actually does
The Android app manages the patch, root rights and two kinds of modules: APM, similar to Magisk, and KPM, injected into the kernel.
A Rust daemon executes the privileged operations. The core relies on KernelPatch.

## How it is wired
```mermaid
flowchart TD
  U((Utilisateur)) --> M[MainActivity.kt]
  M --> C[APatchCli.kt]
  C --> D[apd.rs]
  D --> CL[cli.rs]
  CL --> MO[module.rs]
  CL --> S[supercall.rs]
  S --> K[KernelPatch]
```

## Trying it
No documented command: the APK is downloaded from the Releases section.

## Cost and gotchas
Free. The kernel must have `CONFIG_KALLSYMS=y`, and the SuperKey grants more rights than root: a weak key compromises the device.
Patching the kernel may prevent booting and void the warranty.

## What it is not
Not compatible with all kernels.
The project acknowledges that the documentation is incomplete.

## Alternatives
- Magisk (name cited without a repository path): the reference for the modules whose principle APatch borrows.
- KernelSU (name cited without a repository path): the basis of the interface, another kernel-based root solution.

## For you
Skip: low-level phone administration, with hardware risk and unrelated to data, AI or MLOps.
