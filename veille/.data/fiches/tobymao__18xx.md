---
schema: 1
depot: tobymao/18xx
source_readme_sha: cf5166719ccbbeb0
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier, matière insuffisante]
verdict: ignorer
---

# tobymao/18xx

> **Site libre pour jouer en ligne aux jeux de plateau ferroviaires 18xx.**

## Le problème
Les parties 18xx sont longues, complexes à compter et difficiles à réunir autour d'une table.

## Ce que ça fait vraiment
Application Ruby avec PostgreSQL et Redis, derrière Nginx. Le moteur `lib/engine` applique les actions des joueurs et les règles de chaque titre, publié avec l'accord des ayants droit.

## Comment c'est branché
```mermaid
flowchart TD
  NG["nginx 18xx.conf"] --> API["api.rb"]
  API --> RT["routes"]
  RT --> EN["lib/engine"]
  RT --> MD["models"]
  RT --> AU["lib/auth.rb"]
  API --> RD["redis"]
  SP["spec/lib"] --> EN
```

## Essayer
Aucune commande documentée dans le README ; voir `DEVELOPMENT.md`.

## Coût et pièges
Demande Ruby, PostgreSQL et Redis. Réutiliser un titre ailleurs exige l'accord du concepteur ou de l'éditeur.

## Ce que ce n'est pas
Pas un moteur générique libre de droits pour tout jeu. La licence n'est pas identifiée.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour le travail ; le moteur à actions rejouables peut servir d'exemple de conception.

