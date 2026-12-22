---
schema: 1
depot: SpinalHDL/VexiiRiscv
source_readme_sha: 7318f5e24e9a2196
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# SpinalHDL/VexiiRiscv

> **Cœur RISC-V configurable** en SpinalHDL qui génère du Verilog, pour concepteurs FPGA.

## Le problème
Un processeur libre figé est soit trop gros, soit trop faible pour sa carte.
Il faut pouvoir régler pipeline, caches et MMU selon la cible.

## Ce que ça fait vraiment
Successeur de VexRiscv, il couvre RV32/64 avec extensions, en ordre, simple ou double émission.
Prédiction de branchement, caches et MMU sont optionnels ; il peut démarrer Linux et Debian.
La simulation permet le lockstep avec Spike et la visualisation du pipeline avec Konata.
Le résultat est un fichier `VexiiRiscv.v`.

## Comment c'est branché
```mermaid
flowchart TD
  A["build.sbt"] --> B["src/main générateur du cœur"]
  C["build.mill"] --> B
  D[".gitmodules"] --> B
  B --> E["src/test"]
  F["docker/Dockerfile"] --> G["run_docker.sh"]
  G --> B
  H["doc/litex"] --> B
```

## Essayer
```bash
docker build . -f docker/Dockerfile -t vexiiriscv --progress=plain
```

## Coût et pièges
Gratuit. Les dépendances sont dans l'image Docker ; il faut Scala et sbt sinon.
Aucune carte FPGA n'est prise en charge : les broches sont à définir soi-même.

## Ce que ce n'est pas
Ce n'est pas un produit fini : le README annonce un travail en cours.
Ce n'est pas non plus un SoC prêt à flasher sur une carte.

## Alternatives
- SpinalHDL/VexRiscv : le prédécesseur, plus ancien.

## Pour toi
À ignorer sauf projet d'accélérateur matériel, car c'est de la conception de processeur, loin du quotidien data et MLOps.

