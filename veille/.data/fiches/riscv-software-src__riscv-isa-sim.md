---
schema: 1
depot: riscv-software-src/riscv-isa-sim
source_readme_sha: 138e313519023376
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# riscv-software-src/riscv-isa-sim

> **Spike, simulateur fonctionnel de référence de cœurs RISC-V, pour architectes et développeurs.**

## Le problème
Tester du code ou une nouvelle instruction RISC-V sans matériel est impossible autrement.

## Ce que ça fait vraiment
Il modélise un ou plusieurs harts avec de nombreuses extensions, dont les vecteurs.
Il propose un débogage interactif et une liaison avec OpenOCD et gdb.
Chaque instruction est décrite dans un fichier.

## Comment c'est branché
```mermaid
flowchart TD
  SPK["spike_main/spike.cc"] --> RV["riscv"]
  RV --> INS["riscv/insns"]
  INS --> SF["softfloat"]
  SPK --> FE["fesvr"]
  RV --> CX["customext"]
  CI["ci-tests"] --> SPK
```

## Essayer
```bash
git submodule update --init --recursive
mkdir build
cd build
../configure --prefix=$RISCV
make
spike pk hello
```

## Coût et pièges
Il faut la chaîne riscv-gnu-toolchain, riscv-pk et device-tree-compiler.

## Ce que ce n'est pas
Pas un simulateur précis au cycle près : le modèle est fonctionnel. L'interface C++ interne n'est pas stable.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf travail sur le matériel RISC-V, car ce n'est pas un outil data.

