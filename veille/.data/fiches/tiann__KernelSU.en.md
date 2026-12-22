# tiann/KernelSU

> **Root solution** built into the Android kernel, for advanced users managing their own device.

## The problem
Obtaining and controlling root rights on Android without a framework exposes you to broad, poorly controlled access. KernelSU places this management in the kernel.

## What it actually does
Manages `su` and root access on the kernel side, with per-application profiles to restrict them. A module system with metamodules modifies the system without altering it. A manager application and a daemon talk to the kernel; there are also SELinux controls and a superuser log.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> APP["Manager app MainActivity.kt"]
  APP --> JNI["jni.cc"]
  JNI --> API["supercall.h"]
  CLI["ksud cli.rs"] --> API
  API --> DIS["dispatch.c"]
  DIS --> ALW["allowlist.c"]
  DIS --> PRO["app_profile.c"]
```

## Trying it
No command documented in the README, which refers to the official site for installation and building.

## Cost and gotchas
Official support for GKI 2.0 devices (kernel 5.10+), arm64-v8a and x86_64 architectures; older kernels are built by hand. The README warns that recent kernels cause a failure and a possible kernel panic on x86_64.

## What it is not
It is not an application you can install without touching the system. A poorly prepared device can become unusable, and root weakens the phone's security guarantees.

## Alternatives
- Magisk: the root tool cited by the README, for a different approach from the kernel one.

## For you
Skip it in a professional context, since this is low-level Android modification unrelated to data or AI.
