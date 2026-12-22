---
schema: 1
depot: QuipNetwork/hashsigs-rs
source_readme_sha: d9a519ca3fc03de7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# QuipNetwork/hashsigs-rs

> **Signatures à base de hachage** en Rust, post-quantiques, pour portefeuilles EVM et Solana.

## Le problème
Les signatures classiques des chaînes de blocs ne résisteraient pas à un ordinateur quantique, et les signatures à hachage coûtent cher à vérifier.

## Ce que ça fait vraiment
Implémente SHRINCS : un chemin à état, peu coûteux et limité, et un chemin sans état pour la récupération.
Sert de signeur de référence pour un vérificateur Solidity.
Fournit un programme Solana de vérification et des liaisons WASM et Python.
Publie tailles, temps et coûts en gas par profil.

## Comment c'est branché
```mermaid
flowchart TD
  ts["ts/src/api.ts"] --> wasm["src/wasm"]
  wasm --> shr["src/shrincs"]
  py["py/src/lib.rs"] --> shr
  shr --> ux["shrincs/uxmss.rs"]
  shr --> spc["src/sphincs_plus_c"]
  ux --> wots["src/wots_c"]
  spc --> wots
```

## Essayer
```bash
cargo build --release
cargo test
./bin/build-wasm.sh
```

## Coût et pièges
Rust requis. Le chemin à état exige de suivre les feuilles consommées ; les réutiliser casserait la sécurité, et ce suivi revient à l'intégrateur.
Le profil 128s signe en plusieurs minutes. AGPL-3.0.

## Ce que ce n'est pas
L'API Python est encore en construction ; WOTS+ est déclaré obsolète.
Le budget q20 attend encore une analyse de sécurité. Aucun audit cité dans le README.

## Alternatives
- hashsigs-solidity : le vérificateur Solidity associé, complément plutôt que substitut.

## Pour toi
À ignorer : cryptographie pour chaînes de blocs, hors du champ data, IA et MLOps.

