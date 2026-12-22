---
schema: 1
depot: freenet/web
source_readme_sha: ac33a83b2a256d80
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# freenet/web

> **Code du site freenet.org** (Hugo) et des crates Rust Ghost Keys, pour contributeurs.

## Le problème
Le projet Freenet doit publier son site et délivrer des Ghost Keys vérifiables.

## Ce que ça fait vraiment
`hugo-site` génère le site statique.
`gklib` porte la cryptographie, `gkwasm` la sert au navigateur, `gkverify` ne fait que vérifier dans des contrats Freenet.
Une API (Axum d'après le contexte, écrite « Axom » dans le README) crée les nouvelles clés, et un outil en ligne de commande les utilise.

## Comment c'est branché
```mermaid
flowchart TD
  A["hugo-site/content"] --> B["themes/freenet/layouts"]
  C["rust/gklib"] --> D["rust/gkverify"]
  C --> E["rust/gkwasm"]
  E --> A
  F["rust/cli"] --> C
  G["rust/api/src/routes.rs"] --> C
  A --> G
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Gratuit. Il faut Hugo et Rust pour construire ; la licence est à vérifier.

## Ce que ce n'est pas
Ce n'est pas le logiciel Freenet lui-même, seulement le site et les Ghost Keys.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un site de projet sans rapport avec la data ou l'IA.

