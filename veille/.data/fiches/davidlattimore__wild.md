---
schema: 1
depot: davidlattimore/wild
source_readme_sha: d5a5192409b323ea
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# davidlattimore/wild

> Éditeur de liens écrit en Rust, visant des itérations de développement rapides.

## Le problème
L'édition de liens domine le temps de recompilation des gros projets.

## Ce que ça fait vraiment
Remplace l'éditeur de liens ; le binaire délègue à la bibliothèque `libwild`.
L'édition incrémentale est prévue mais pas encore faite.
`linker-diff` compare les sorties à celles d'autres éditeurs de liens ; bancs sur ELF, Wasm et Mach-O.

## Comment c'est branché
```mermaid
flowchart TD
  W["wild/src/main.rs"] --> LW["libwild"]
  LW --> LU["linker-utils"]
  LW --> LL["linker-layout"]
  WT["wild/tests"] --> W
  LD["linker-diff"] --> LU
  BM["benchmarks/runner"] --> W
```

## Essayer
```bash
cargo binstall wild-linker
brew install wild-linker/wild/wild
cargo install --locked wild-linker
```

## Coût et pièges
Gratuit, Apache-2.0. La compilation depuis les sources demande la toolchain Rust.

## Ce que ce n'est pas
Pas encore incrémental.
Pas un compilateur ; le support des scripts de liaison est documenté à part.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller : intéressant si tu compiles des extensions Rust ou C++ lourdes, sinon sans effet.

