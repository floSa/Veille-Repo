---
schema: 1
depot: bittide/bittide-hardware
source_readme_sha: c2a8a0be5d791f0d
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# bittide/bittide-hardware

> **Implémentation FPGA du système bittide**, architecture distribuée à horloge logique, pour chercheurs en matériel.

## Le problème
Les systèmes distribués classiques souffrent de latences de queue imprévisibles.
Bittide propose un ordonnancement synchrone planifié à l'avance.

## Ce que ça fait vraiment
Décrit le matériel en Haskell Clash, avec un firmware en Rust et C.
Cible des FPGA Vivado et des cartes d'ajustement d'horloge SkyWorks.
Les cartes mémoire générées par Haskell alimentent la couche HAL du firmware.

## Comment c'est branché
```mermaid
flowchart TD
  CORE["bittide/src/Bittide"] --> INST["bittide-instances"]
  INST --> SHAKE["bittide-shake"]
  INST --> HAL["bittide-hal"]
  HAL --> SYS["bittide-sys"]
  SYS --> BIN["firmware-binaries"]
  NIX["flake.nix"] --> SHAKE
```

## Essayer
```bash
nix develop
cabal update
cabal build all
./cargo.sh build
```

## Coût et pièges
Environ 20 Go de disque, Nix, et du matériel FPGA spécialisé. Le catalogue ne voit aucune licence, malgré un en-tête SPDX Apache-2.0 dans le README.

## Ce que ce n'est pas
Ce n'est pas un produit officiel de Google.
Ce n'est pas terminé : le README le dit en cours de développement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : recherche matérielle qui exige des FPGA dédiés, sans application ML à portée.

