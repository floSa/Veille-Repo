---
schema: 1
depot: AFLplusplus/LibAFL
source_readme_sha: 931770d86d939c7f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# AFLplusplus/LibAFL

> **Briques Rust** pour assembler un fuzzer sur mesure, destinées aux ingénieurs en sécurité logicielle.

## Le problème
Un fuzzer prêt à l'emploi se personnalise mal dès que la cible ou le format d'entrée sort de l'ordinaire.
En écrire un de zéro est long.

## Ce que ça fait vraiment
Le crate `libafl` fournit les composants remplaçables (entrées, ordonnancement, communication LLMP entre cœurs et machines).
L'instrumentation vient de SanitizerCoverage, Frida, QEMU ou TinyInst.
Des exemples complets se trouvent dans `fuzzers/`, lancés avec `just`.
Un mode `no_std` vise les cibles embarquées.

## Comment c'est branché
```mermaid
flowchart TD
  T["crates/libafl_targets"] --> A["crates/libafl"]
  Q["crates/libafl_qemu"] --> A
  L["crates/libafl_libfuzzer"] --> T
  F["fuzzers/inprocess"] --> A
  G["fuzzers/binary_only"] --> Q
  I["bindings/pylibafl"] --> A
```

## Essayer
```bash
rustup update stable
git clone https://github.com/AFLplusplus/LibAFL
cargo build --release
just run
```

## Coût et pièges
Rust récent, LLVM/clang (15 à 18.1.3 d'après le README) et `just` sont nécessaires.
La licence n'est pas identifiée par GitHub : à lire avant tout usage.

## Ce que ce n'est pas
Ce n'est pas un fuzzer clé en main comme un binaire à lancer : on écrit du Rust.
Le livre de documentation est signalé comme en cours.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller si tu dois tester la robustesse d'un parseur de données natif ; sinon le ticket d'entrée Rust ne se justifie pas.

