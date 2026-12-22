---
schema: 1
depot: mit-pdos/xv6-public
source_readme_sha: 8f447a77c94261d3
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# mit-pdos/xv6-public

> **Réimplémentation pédagogique** d'Unix version 6 pour x86, support d'un cours du MIT.

## Le problème
Les noyaux réels sont trop vastes pour apprendre comment fonctionne un système.

## Ce que ça fait vraiment
Petit noyau en C et assembleur : processus, mémoire virtuelle, système de fichiers, pilotes.
Le chargeur lance main.c ; les programmes utilisateur passent par les appels système.
Fonctionne sur x86 multiprocesseur, via QEMU.

## Comment c'est branché
```mermaid
flowchart TD
  BA["bootasm.S"] --> BM["bootmain.c"]
  BM --> MA["main.c"]
  MA --> PR["proc.c"]
  MA --> VM["vm.c"]
  SH["sh.c"] --> SY["syscall.c"]
  SY --> FS["fs.c"]
  FS --> IDE["ide.c"]
```

## Essayer
```bash
make
make qemu
```
Hors x86 ELF : `make TOOLPREFIX=i386-jos-elf-` avec un compilateur croisé.

## Coût et pièges
Gratuit ; il faut gcc et QEMU. La version x86 n'est plus maintenue.

## Ce que ce n'est pas
Pas un système utilisable en production ; les rapports de bogues ne sont plus traités.

## Alternatives
mit-pdos/xv6-riscv : la version RISC-V, maintenue, à préférer.

## Pour toi
Ignorer ce dépôt abandonné : pour apprendre les systèmes, prendre la version RISC-V.

