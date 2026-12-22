---
schema: 1
depot: mit-pdos/xv6-riscv
source_readme_sha: 62e7b5718d95ed57
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: ignorer
---

# mit-pdos/xv6-riscv

> **Système Unix pédagogique** sur RISC-V, support du cours 6.1810 du MIT.

## Le problème
Les noyaux réels sont trop gros pour apprendre comment fonctionne un système d'exploitation.

## Ce que ça fait vraiment
Réimplémente Unix V6 en C ANSI pour RISC-V multiprocesseur.
Couvre appels système, processus, mémoire virtuelle, fichiers, journalisation et disque virtio.
Fournit un shell et quelques programmes.
Les auteurs privilégient la clarté aux nouvelles fonctions.

## Comment c'est branché
```mermaid
flowchart TD
  sh["user/sh.c"] --> sys["syscall.c"]
  trap["trap.c"] --> sys
  sys --> proc["proc.c"]
  proc --> vm["vm.c"]
  sys --> fs["fs.c"]
  fs --> log["log.c"]
  fs --> disk["virtio_disk.c"]
```

## Essayer
```bash
make qemu
```

## Coût et pièges
Gratuit. Il faut la chaîne RISC-V newlib et qemu pour riscv64.

## Ce que ce n'est pas
Pas un système à utiliser en production.
Pas un cours complet : les ressources sont sur le site du 6.1810.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour le travail courant ; à reprendre seulement pour étudier les systèmes d'exploitation par le code.

