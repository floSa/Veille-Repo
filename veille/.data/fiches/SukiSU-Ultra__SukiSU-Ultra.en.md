# SukiSU-Ultra/SukiSU-Ultra

> **Kernel-level Android root solution**, derived from KernelSU.

## The problem
Getting and controlling root access on your own device requires kernel integration.

## What it actually does
Manages `su` and per-app root permissions with profiles.
A manager app and a `ksud` daemon talk to the kernel.
Supports KPM modules and susfs configuration, which hides root.

## How it is wired
```mermaid
flowchart TD
  UI["MainActivity.kt"] --> SVC["KsuService.kt"]
  SVC --> SC["dispatch.c"]
  KSUD["ksud"] --> UAPI["supercall.h"]
  SC --> UAPI
  SC --> AL["allowlist.c"]
  SC --> SEL["sepolicy.c"]
```

## Trying it
No documented command: flash a boot image (GKI) or compile the kernel, per `guide/installation.md`.

## Cost and gotchas
Free (GPL-3.0). Flashing a kernel can brick the device. Mostly `arm64-v8a`; old kernels must be compiled by hand.

## What it is not
It is not official KernelSU: compatibility diverges.
Hiding root may breach the terms of some applications.

## Alternatives
- tiann/KernelSU: the original project.
- Magisk: another root tool mentioned.

## For you
Skip: risky Android customization, unrelated to data or MLOps.
