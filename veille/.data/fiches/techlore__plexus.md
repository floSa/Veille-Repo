---
schema: 1
depot: techlore/plexus
source_readme_sha: af6b318c651065ed
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# techlore/plexus

> **Base collaborative** de compatibilité des applications Android sur téléphones sans services Google.

## Le problème
Sur une ROM sans Google Play Services ou avec microG, on ignore si une application fonctionnera.
Les retours sont dispersés.

## Ce que ça fait vraiment
Le service indique quelles applications marchent, échouent ou sont limitées, d'après des notes de la communauté.
Les données se consultent sur le site, dans l'application Android ou par une API documentée.
Le dépôt contient l'API et le site, écrits avec Phoenix.

## Comment c'est branché
```mermaid
flowchart TD
  R["router.ex"] --> AC["app_controller.ex"]
  R --> RC["rating_controller.ex"]
  R --> H["live/home_live.ex"]
  AC --> A["plexus/apps.ex"]
  RC --> RT["plexus/ratings.ex"]
  A --> REPO["plexus/repo.ex"]
  RT --> REPO
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Consultation gratuite ; licence GPL-3.0 pour le code.
La qualité dépend des contributions.

## Ce que ce n'est pas
Ce n'est pas l'application Android : ce suivi de tickets concerne l'API et le site.
Les notes ne garantissent pas le fonctionnement sur ton appareil.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile pour un téléphone dégooglisé, sans rôle dans un travail data.

