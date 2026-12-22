---
schema: 1
depot: adam-maj/tiny-gpu
source_readme_sha: 022cf7134da4fcfa
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dernier commit ancien]
verdict: surveiller
---

# adam-maj/tiny-gpu

> **GPU minimal en Verilog, pour comprendre le matériel parallèle de l'intérieur.**

## Le problème
Les détails des GPU modernes sont propriétaires et les implémentations libres trop complexes pour apprendre.

## Ce que ça fait vraiment
Moins de 15 fichiers documentés : répartiteur, coeurs, contrôleurs mémoire, ISA de 11 instructions, noyaux d'addition et de multiplication matricielles, simulation avec traces.

## Comment c'est branché
```mermaid
flowchart TD
  GPU["gpu.sv"] --> DCR["dcr.sv"]
  GPU --> DSP["dispatch.sv"]
  GPU --> CTL["controller.sv"]
  DSP --> CO["core.sv"]
  CO --> SCH["scheduler.sv"]
  CO --> ALU["alu.sv"]
  CO --> LSU["lsu.sv"]
```

## Essayer
```bash
brew install icarus-verilog
pip3 install cocotb
make test_matadd
make test_matmul
```

## Coût et pièges
Gratuit. Il faut aussi `sv2v` et un dossier `build`. Sans licence, la réutilisation n'est pas autorisée par défaut.

## Ce que ce n'est pas
Pas un GPU utilisable : 8 bits, cache en cours, pas de divergence de branches ni de pipeline.

## Alternatives
- Miaow et VeriGPU : plus complets, donc plus difficiles à lire.

## Pour toi
Lecture formatrice pour comprendre SIMD et coût mémoire avant d'optimiser de l'entraînement ou de l'inférence.

