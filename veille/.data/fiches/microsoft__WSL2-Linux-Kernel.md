---
schema: 1
depot: microsoft/WSL2-Linux-Kernel
source_readme_sha: 14e4f927f28dea68
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# microsoft/WSL2-Linux-Kernel

> **Sources et configuration du noyau Linux de WSL2**, pour qui veut compiler un noyau personnalisé.

## Le problème
Le noyau fourni avec WSL2 n'active pas forcément le module ou l'option dont on a besoin.

## Ce que ça fait vraiment
Fournit le noyau et sa configuration `Microsoft/config-wsl`.
On compile, on installe les modules, les en-têtes et `perf`, puis un script les emballe dans un VHDX.
Le noyau personnalisé se déclare dans `.wslconfig`.

## Comment c'est branché
```mermaid
flowchart TD
  KC["Kconfig"] --> MK["Makefile"]
  MK --> ARCH["arch/x86 et arm64"]
  ARCH --> KERN["kernel/"]
  KERN --> DRV["drivers/"]
  TOOLS["tools/perf"] --> UAPI["include/uapi"]
```

## Essayer
```bash
sudo apt install build-essential flex bison dwarves libssl-dev libelf-dev cpio qemu-utils rsync
make menuconfig KCONFIG_CONFIG=Microsoft/config-wsl
make KCONFIG_CONFIG=Microsoft/config-wsl && make INSTALL_MOD_PATH="$PWD/modules" modules_install
```

## Coût et pièges
Gratuit, mais compilation longue et gourmande en disque.
Un noyau maison peut casser WSL ; garder le moyen de revenir au noyau d'origine.

## Ce que ce n'est pas
Ce n'est pas une distribution Linux ni le produit WSL.
Les bugs et demandes se déposent sur le dépôt microsoft/WSL, pas ici.

## Alternatives
- microsoft/WSL : l'endroit où signaler un problème avant de recompiler.

## Pour toi
À surveiller : tu travailles peut-être sous WSL2, et ce dépôt sert le jour où un module noyau manque pour Docker ou un périphérique.

