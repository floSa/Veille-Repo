---
schema: 1
depot: Stremio/stremio-core
source_readme_sha: 9d434826fddb4718
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# Stremio/stremio-core

> **Moteur Rust commun** aux applications Stremio, pour développeurs de clients ou d'addons.

## Le problème
Dupliquer la logique d'un lecteur multimédia sur chaque plateforme multiplie les bugs.

## Ce que ça fait vraiment
Gère profil, bibliothèque, protocole d'addons, lecture et liens profonds.
Architecture inspirée d'Elm : actions, modèles, effets via un trait `Env`.
`stremio-core-web` l'expose en WASM.

## Comment c'est branché
```mermaid
flowchart TD
  UI["UI plateforme"] --> W["stremio-core-web"]
  W --> R["src/runtime"]
  R --> M["src/models"]
  M --> T["src/types"]
  M --> A["src/addon_transport"]
  A --> X["Addons distants"]
```

## Essayer
```bash
cargo test
cargo build
```

## Coût et pièges
Rust 1.77 ou plus récent.
Le module d'analytics s'active par option de compilation.

## Ce que ce n'est pas
Ce n'est pas une application : aucune interface ici, et aucun contenu hébergé.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer hors intérêt pour une architecture Elm en Rust : aucun usage data.

