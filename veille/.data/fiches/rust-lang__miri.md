---
schema: 1
depot: rust-lang/miri
source_readme_sha: 2a49a1cfdceaaa53
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# rust-lang/miri

> **Détecteur de comportements indéfinis** qui interprète le code Rust et ses tests.

## Le problème
Un bloc `unsafe` fautif peut passer tous les tests et casser plus tard.

## Ce que ça fait vraiment
Détecte accès hors limites, mémoire non initialisée, courses de données et fuites.
Vérifie de façon expérimentale les règles d'aliasing (Stacked et Tree Borrows).
Peut émuler d'autres cibles, dont des architectures big-endian.
Explore plusieurs exécutions par graines.

## Comment c'est branché
```mermaid
flowchart TD
  CG["cargo-miri"] --> BIN["src/bin/miri.rs"]
  BIN --> EV["src/eval.rs"]
  EV --> SH["src/shims"]
  EV --> CC["src/concurrency"]
  EV --> BT["src/borrow_tracker"]
  T["tests/fail"] --> BIN
```

## Essayer
```bash
rustup +nightly component add miri
cargo miri test
cargo miri run
```

## Coût et pièges
Gratuit (Apache-2.0). Toolchain Rust nightly obligatoire. Exécution interprétée et lente ; réseau et la plupart des appels FFI non pris en charge.

## Ce que ce n'est pas
Ce n'est pas une preuve de correction : il ne juge que les exécutions testées.
Ce n'est pas un bac à sable de sécurité, et son aléatoire est impropre à la cryptographie.

## Alternatives
- loom : spécialisé dans le code atomique compliqué.

## Pour toi
Surveiller : indispensable si tu écris des extensions Rust avec `unsafe`, sans objet pour du pur Python.

