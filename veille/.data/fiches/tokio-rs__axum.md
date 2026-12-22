---
schema: 1
depot: tokio-rs/axum
source_readme_sha: 686118c46e57e581
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [matière insuffisante]
verdict: surveiller
---

# tokio-rs/axum

> **Cadre web Rust** fondé sur des handlers et des extracteurs, pour développeurs d'API.

## Le problème
Router des requêtes et en extraire les données à la main, en Rust, demande beaucoup de code répétitif.

## Ce que ça fait vraiment
D'après le code : le serveur passe la requête au routeur, puis aux middlewares et au handler.
Les arguments du handler sont des extracteurs ; le résultat devient une réponse par `IntoResponse`.
`axum-extra` et `axum-macros` ajoutent extracteurs et diagnostics.

## Comment c'est branché
```mermaid
flowchart TD
  S["serve.rs"] --> R["path_router.rs"]
  R --> M["from_fn.rs"]
  R --> H["handler"]
  H --> E["extract"]
  E --> C["axum-core"]
  H --> I["into_response.rs"]
```

## Essayer
Aucune commande documentée dans le texte fourni.

## Coût et pièges
Gratuit, mais demande de connaître Rust. Le README fourni ne contient qu'un renvoi vers `axum/README.md`.

## Ce que ce n'est pas
Pas un cadre complet avec base de données et authentification.
Cette fiche repose sur le code, pas sur la documentation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : option pour servir une API d'inférence en Rust, mais la matière fournie ne permet pas d'en juger davantage.

