# CachyOS/linux-cachyos

> **Optimized Linux kernels** with several schedulers, for users of Arch and derivatives.

## The problem
The generic kernel is tuned neither for your processor nor for your workload.

## What it actually does
PKGBUILD packages with BORE, EEVDF and BMQ schedulers, LTO, AutoFDO, server, real-time and hardened variants, and a per-cgroup VRAM controller.

## How it is wired
```mermaid
flowchart TD
  P["linux-cachyos/PKGBUILD"] --> C["linux-cachyos/config"]
  B["linux-cachyos-bore/PKGBUILD"] --> C2["linux-cachyos-bore/config"]
  P --> SI[".SRCINFO"]
  SC["srcinfo.sh"] --> SI
  TR["tag-release.sh"] --> AUR["aur-push.sh"]
  SI --> AUR
```

## Trying it
```bash
curl -O https://mirror.cachyos.org/cachyos-repo.tar.xz
tar xvf cachyos-repo.tar.xz && cd cachyos-repo
sudo ./cachyos-repo.sh
```

## Cost and gotchas
The script modifies `pacman.conf` and may install a forked pacman. Check your CPU's instruction level. SCX is incompatible with BMQ.

## What it is not
Not a solution for Debian, Ubuntu or WSL; the Fedora, Gentoo and NixOS ports are community-run.

## Alternatives
- xddxdd/nix-cachyos-kernel: the same kernels precompiled for NixOS.
- Szowisz/CachyOS-kernels: ebuilds for Gentoo.

## For you
Watch: the per-cgroup VRAM controller could be of interest for a shared GPU server, on Arch only.
