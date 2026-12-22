---
schema: 1
depot: brave/adblock-rust
source_readme_sha: 2f6e62c5187d2646
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# brave/adblock-rust

> **Moteur de blocage publicitaire de Brave, réutilisable en Rust, Node ou WASM.**

## Le problème
Appliquer des milliers de règles de filtrage à chaque requête doit rester rapide.
Réécrire la syntaxe des listes existantes est coûteux.

## Ce que ça fait vraiment
Il analyse les listes en règles réseau et cosmétiques, compilées en flatbuffers.
Il gère la syntaxe hosts, des extensions uBlock Origin et la conversion au format de blocage iOS.
Liaisons Rust, npm et Python (communautaire).

## Comment c'est branché
```mermaid
flowchart TD
  lst["src/lists.rs"] --> nf["filters/network.rs"]
  nf --> fb["fb_network_builder.rs"]
  eng["src/engine.rs"] --> blk["src/blocker.rs"]
  blk --> fb
  eng --> cos["cosmetic_filter_cache.rs"]
  js["js/src/lib.rs"] --> lib["src/lib.rs"]
  lib --> eng
```

## Essayer
Aucune commande documentée : le README renvoie à docs.rs et aux exemples Rust et NodeJS.

## Coût et pièges
Gratuit, licence MPL-2.0 ; les listes de filtres ne sont pas décrites comme fournies.
Le moteur est mono-thread par défaut.

## Ce que ce n'est pas
Ce n'est pas une extension de navigateur prête à installer.
Ce n'est pas un proxy : il décide, l'intégration reste à faire.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile si tu collectes des pages web et veux filtrer publicités et traqueurs dans un pipeline, via la liaison Python communautaire.

