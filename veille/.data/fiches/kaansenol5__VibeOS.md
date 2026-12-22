---
schema: 1
depot: kaansenol5/VibeOS
source_readme_sha: 01ffe06efdf6f066
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# kaansenol5/VibeOS

> **Système d'exploitation ARM64 amateur**, écrit avec Claude Code, pour curieux du bas niveau.

## Le problème
Mesurer jusqu'où un agent de code peut aller sur un projet système complet demande un exemple concret, avec son historique.

## Ce que ça fait vraiment
Noyau maison avec multitâche, FAT32, pile TCP/IP et TLS 1.2. Bureau graphique, navigateur, terminal, éditeur, TCC, MicroPython et DOOM. Tourne sur QEMU et Raspberry Pi Zero 2W. Les 64 sessions de développement sont journalisées.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile et linker.ld"] --> BOOT["boot/boot.S"]
  BOOT --> KER["kernel/"]
  KER --> HAL["kernel/hal/"]
  KER --> LIBC["kernel/libc/"]
  LIBC --> ULIB["user/lib/"]
  ULIB --> UBIN["user/bin/"]
  UBIN --> MPY["micropython/"]
```

## Essayer
```bash
brew install aarch64-elf-gcc qemu
make disk
make run
```

## Coût et pièges
Il faut `aarch64-elf-gcc` et QEMU. La compilation peut échouer sans cloner TLSe dans `vendor/`. `doom1.wad` n'est pas fourni. `make install` partitionne la carte SD visée : vérifier le disque.

## Ce que ce n'est pas
Pas un système pour un usage réel : l'auteur dit que tout ne marche pas et que certaines parties ne sont pas testées. Ni réseau ni audio sur le Pi. Le code tiers garde ses licences (GPL-2.0, LGPL-2.1).

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller pour les journaux de session : c'est un retour d'expérience sur le développement assisté par agent, pas un outil à intégrer.

