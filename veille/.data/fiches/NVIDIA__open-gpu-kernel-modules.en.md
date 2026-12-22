# NVIDIA/open-gpu-kernel-modules

> **Sources of NVIDIA's Linux kernel modules**, for administrators of GPU machines.

## The problem
Closed modules make it harder to diagnose the driver and adapt it to a particular kernel.

## What it actually does
Publishes the kernel interface layer (`kernel-open`) and the OS-independent code (`src`).
Produces the `nvidia`, `nvidia-drm`, `nvidia-modeset` and `nvidia-uvm` modules.
A script extracts firmware for the Nouveau driver.
Works with Turing and newer GPUs.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile"] --> OS["src/nvidia"]
  MK --> KO["kernel-open/nvidia"]
  OS --> KO
  COM["src/common"] --> UVM["kernel-open/nvidia-uvm"]
  MS["src/nvidia-modeset"] --> KM["kernel-open/nvidia-modeset"]
  NV["nouveau"] --> OS
```

## Trying it
```bash
make modules -j$(nproc)
make modules_install -j$(nproc)
```

## Cost and gotchas
The modules require the GSP firmware and user space of the same version (615.78.08 here). Uninstall the old modules first.

## What it is not
Not a complete driver: CUDA and user space remain proprietary.
The repository is a per-version snapshot, without detailed history.

## Alternatives
No alternative named in the README, apart from Nouveau, mentioned as an integration.

## For you
Watch it if you administer your GPU servers, as the code helps with diagnosis; otherwise the distribution packages are enough.
