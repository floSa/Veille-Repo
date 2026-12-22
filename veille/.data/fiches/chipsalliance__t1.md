---
schema: 1
depot: chipsalliance/t1
source_readme_sha: b5aa7f19af16ddff
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: expérimental
gouvernance: fondation
alertes: []
verdict: ignorer
---

# chipsalliance/t1

> **Générateur en Chisel d'un processeur vectoriel RISC-V à lanes, pour concepteurs de puces.**

## Le problème
Explorer un cœur vectoriel performant demande de régler largeurs, mémoires et unités, puis de vérifier la conformité.

## Ce que ça fait vraiment
Génère une unité vectorielle Zve32f ou Zve32x configurable, avec chaînage et registres en SRAM. L'émulateur Verilator ou VCS est comparé à Spike par test différentiel. Le cœur scalaire Rocket fourni n'est pas officiellement supporté ; les programmes sont bare-metal.

## Comment c'est branché
```mermaid
flowchart TD
  DEPS["dependencies"] --> T1["t1/src"]
  ROCKET["rocketv/src"] --> TILE["T1RocketTile.scala"]
  T1 --> TILE
  ELAB["elaborator/src"] --> TILE
  TILE --> EMU["t1emu TestBench"]
  EMU --> DIFF["difftest"]
  TESTS["tests"] --> EMU
```

## Essayer
```bash
nix build .#t1.elaborator
nix develop -c t1-helper run -i t1emu -c blastoise -e vcs-emu intrinsic.linear_normalization
make list-configs
```

## Coût et pièges
Nix avec flakes est le système de build principal. La variante VCS de l'émulateur suppose une licence d'outil commercial ; Verilator est l'autre voie.

## Ce que ce n'est pas
Ce n'est pas une puce disponible ni un accélérateur utilisable depuis Python. Pas de système d'exploitation ni de cohérence de cache.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car c'est de la conception matérielle : intéressant pour comprendre le calcul vectoriel, sans usage en MLOps.

