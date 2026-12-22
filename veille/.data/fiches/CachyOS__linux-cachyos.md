---
schema: 1
depot: CachyOS/linux-cachyos
source_readme_sha: 5d406e52afe9659c
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# CachyOS/linux-cachyos

> **Noyaux Linux optimisés** avec plusieurs ordonnanceurs, pour utilisateurs d'Arch et dérivés.

## Le problème
Le noyau générique n'est réglé ni pour ton processeur ni pour ta charge.

## Ce que ça fait vraiment
Paquets PKGBUILD avec ordonnanceurs BORE, EEVDF et BMQ, LTO, AutoFDO, variantes serveur, temps réel et durcie, et un contrôleur de VRAM par cgroup.

## Comment c'est branché
```mermaid
flowchart TD
  P["linux-cachyos/PKGBUILD"] --> C["linux-cachyos/config"]
  B["linux-cachyos-bore/PKGBUILD"] --> C2["linux-cachyos-bore/config"]
  P --> SI[".SRCINFO"]
  SC["srcinfo.sh"] --> SI
  TR["tag-release.sh"] --> AUR["aur-push.sh"]
  SI --> AUR
```

## Essayer
```bash
curl -O https://mirror.cachyos.org/cachyos-repo.tar.xz
tar xvf cachyos-repo.tar.xz && cd cachyos-repo
sudo ./cachyos-repo.sh
```

## Coût et pièges
Le script modifie `pacman.conf` et peut installer un pacman forké. Vérifier le niveau d'instructions du CPU. SCX incompatible avec BMQ.

## Ce que ce n'est pas
Pas une solution pour Debian, Ubuntu ou WSL ; les portages Fedora, Gentoo et NixOS sont communautaires.

## Alternatives
- xddxdd/nix-cachyos-kernel : mêmes noyaux précompilés pour NixOS.
- Szowisz/CachyOS-kernels : ebuilds pour Gentoo.

## Pour toi
Surveiller : le contrôleur de VRAM par cgroup peut intéresser un serveur GPU partagé, sous Arch seulement.

