---
schema: 1
depot: laravel/rust
source_readme_sha: 04ecba700f902854
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# laravel/rust

> Squelette de framework web full-stack Laravel écrit en Rust, avec frontend Inertia en React ou Vue.

## Le problème
Les développeurs Laravel veulent la même productivité (routage, ORM, jobs) côté Rust.

## Ce que ça fait vraiment
Le dépôt est un squelette d'application : `main.rs` démarre l'application de `app.rs`, qui monte les routes web, des handlers et un middleware Inertia. Les handlers s'appuient sur les modèles et migrations, et rendent des pages React ou Vue compilées par Vite. Des skills guident les agents. Le README annonce routage, validation, ORM, migrations, jobs et diffusion temps réel.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/main.rs"] --> B["src/app.rs"]
  B --> C["src/routes/web.rs"]
  C --> D["src/http/handlers/welcome.rs"]
  C --> E["handle_inertia_requests.rs"]
  D --> F["src/models/user.rs"]
  E --> G["resources/js/app.tsx"]
  K["vite.config.ts"] --> G
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide d'installation.

## Coût et pièges
Gratuit, MIT. Rust et Node (pour Vite) nécessaires d'après la structure du dépôt, sans mention dans le README. Dépôt créé en octobre 2026 : jeune.

## Ce que ce n'est pas
Pas une réécriture prête à remplacer Laravel PHP : le README n'indique aucune compatibilité avec les applications PHP existantes.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : c'est du web, pas de la data ; à relire seulement si tu veux exposer des services Rust avec un front intégré.

