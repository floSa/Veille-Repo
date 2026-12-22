---
schema: 1
depot: OpenXiangShan/XiangShan
source_readme_sha: fad42857a491d9e0
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# OpenXiangShan/XiangShan

> **Un processeur RISC-V open source** écrit en Chisel, pour la recherche en architecture et le silicium.

## Le problème
Les cœurs performants sont fermés, ce qui empêche d'étudier et de modifier une microarchitecture moderne.
La vérification d'une puce demande un outillage lourd.

## Ce que ça fait vraiment
Génère en Verilog un SoC avec cœur à exécution dans le désordre, caches L1 à L3 et périphériques AXI4.
Simule avec Verilator et compare à l'émulateur NEMU via `difftest`.
La génération Kunminghu évolue sur les branches `kunminghu-v2` et `kunminghu-v3`, la première étant conseillée.
`xspdb` permet de déboguer pas à pas depuis Python.

## Comment c'est branché
```mermaid
flowchart TD
  top["top/Top.scala"] --> soc["system/SoC.scala"]
  soc --> ifu["frontend/IFU.scala"]
  ifu --> ren["backend/rename/Rename.scala"]
  ren --> rob["backend/rob/Rob.scala"]
  rob --> dc["DCacheWrapper.scala"]
  dc --> l2["huancun et coupledL2"]
  top --> diff["difftest"]
```

## Essayer
```bash
make init
make verilog
make emu CONFIG=MinimalConfig EMU_THREADS=2 -j10
./build/emu -b 0 -e 0 -i ./ready-to-run/coremark-2-iteration.bin --diff ./ready-to-run/riscv64-nemu-interpreter-so
```

## Coût et pièges
Gratuit, mais demande `mill`, Verilator, des variables d'environnement vers NEMU et AM, et une machine solide pour compiler.
La branche v3 est instable.

## Ce que ce n'est pas
Ce n'est pas une carte ou une puce à acheter, ni un accélérateur d'IA.
La prise en main suppose des compétences en conception matérielle.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller par curiosité pour le matériel ouvert : rien ici ne sert directement un entraînement ou un déploiement de modèle.

