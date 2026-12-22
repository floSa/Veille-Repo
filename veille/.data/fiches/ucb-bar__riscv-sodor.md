---
schema: 1
depot: ucb-bar/riscv-sodor
source_readme_sha: 5e1c6bd0985e224d
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# ucb-bar/riscv-sodor

> **Petits processeurs RISC-V** pédagogiques écrits en Chisel, pour étudiants en architecture.

## Le problème
Comprendre un pipeline sur un cœur industriel est décourageant. Il manque des implémentations courtes et comparables.

## Ce que ça fait vraiment
Cœurs RV32I à 1, 2, 3 et 5 étages, plus une version microcodée, reliés à une mémoire scratchpad et au débogage JTAG ou TSI. Intégrés au générateur Chipyard et simulés avec Verilator.

## Comment c'est branché
```mermaid
flowchart TD
  CO["common/consts.scala"] --> C1["rv32_1stage/core.scala"]
  CO --> C5["rv32_5stage/core.scala"]
  C1 --> TI["sodor_tile.scala"]
  C5 --> TI
  TI --> ME["memory.scala"]
  TI --> DB["debug.scala"]
  SC["SodorConfigs.scala"] --> TI
```

## Essayer
```bash
cd emulator/rv32_1stage
make generated-src/Top.v
```

## Coût et pièges
Gratuit, mais le dépôt ne s'exécute pas seul : il faut installer Chipyard. Certains documents de `doc/` sont datés.

## Ce que ce n'est pas
Ni un processeur de production, ni un cœur avec mémoire virtuelle : seul le mode machine est implémenté. L'ancienne version autonome n'est plus maintenue.

## Alternatives
Aucune comparée dans le README.

## Pour toi
À ignorer sauf curiosité pour le matériel : c'est de l'enseignement d'architecture des processeurs, loin du MLOps.

