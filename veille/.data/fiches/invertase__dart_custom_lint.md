---
schema: 1
depot: invertase/dart_custom_lint
source_readme_sha: 23059c1fdd17025c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [archivé]
verdict: ignorer
---

# invertase/dart_custom_lint

> **Outils pour écrire des règles de lint Dart personnalisées, désormais sans développement actif.**

## Le problème
Dart ne peut pas couvrir toutes les règles, notamment celles propres à des paquets tiers.

## Ce que ça fait vraiment
Permet d'écrire des règles, correctifs rapides et assistances, de les lancer en ligne de commande pour la CI, avec débogueur et rechargement à chaud. Le mainteneur recommande maintenant le paquet officiel `analysis_server_plugin`.

## Comment c'est branché
```mermaid
flowchart TD
  MELOS["melos.yaml"] --> CLI["custom_lint"]
  CLI --> BUILD["custom_lint_builder"]
  BUILD --> CORE["custom_lint_core"]
  CORE --> VIS["custom_lint_visitor"]
  GEN["lint_visitor_generator"] --> VIS
```

## Essayer
```bash
dart run custom_lint
```

## Coût et pièges
Gratuit, pour un projet Dart. `dart analyze` ne voit pas ces règles : il faut la commande dédiée en CI.

## Ce que ce n'est pas
Ce n'est plus un projet maintenu. Ce n'est pas un jeu de règles prêtes à l'emploi mais un moyen d'en écrire.

## Alternatives
Le paquet officiel `analysis_server_plugin`, recommandé par le README.

## Pour toi
Ignorer, car il est archivé et propre à Dart, hors de ta pile data.

