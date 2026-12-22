---
schema: 1
depot: memtest86plus/memtest86plus
source_readme_sha: 423ee5898691a90c
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: adopter
---

# memtest86plus/memtest86plus

> **Testeur** de mémoire autonome, démarré sans système d'exploitation, pour diagnostiquer une machine.

## Le problème
Une barrette défectueuse provoque plantages et corruptions, que les tests du BIOS détectent mal.

## Ce que ça fait vraiment
Démarre par BIOS, UEFI ou chargeur sur x86, AArch64 et LoongArch64, exécute des motifs de test sur presque toute la RAM avec plusieurs cœurs, et affiche les adresses en erreur, exportables pour badram, memmap ou Windows.

## Comment c'est branché
```mermaid
flowchart TD
  H["boot/x86/header.S"] --> M["app/main.c"]
  E["boot/efisetup.c"] --> M
  M --> SMP["system/smp.c"]
  M --> PM["system/pmem.c"]
  M --> T["tests/tests.c"]
  M --> R["app/reports.c"]
  R --> B["app/badram.c"]
```

## Essayer
```bash
cd build/x86_64
make
make iso
```
Des binaires sont aussi disponibles sur memtest.org.

## Coût et pièges
L'ISO s'écrit directement sur la clé (type `dd`), ce qui efface son contenu. Avec Secure Boot, il faut ajouter le certificat au firmware.

## Ce que ce n'est pas
Pas un diagnostic complet du PC : une erreur peut venir du CPU ou de la carte mère, et le test tourne sans fin.

## Alternatives
PCMemTest et MemTest-86 sont les ancêtres ; le README ne les présente pas comme alternatives.

## Pour toi
À adopter : avant d'accuser un entraînement ou un pipeline instable sur une station locale, une passe valide la RAM.

