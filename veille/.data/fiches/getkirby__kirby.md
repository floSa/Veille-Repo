---
schema: 1
depot: getkirby/kirby
source_readme_sha: c0e5ccc03c595861
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: payant
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# getkirby/kirby

> **CMS en PHP** à panneau personnalisable, pour développeurs et éditeurs de sites.

## Le problème
Les CMS imposent souvent leur modèle de contenu et leur interface d'édition. On veut un back-office taillé pour le projet.

## Ce que ça fait vraiment
Noyau PHP qui gère contenu et requêtes, sans base de données obligatoire. Panneau d'administration composable avec formulaires, galeries, articles et feuilles de calcul, servi côté serveur et par une interface front. API REST.

## Comment c'est branché
```mermaid
flowchart TD
  R["router.php"] --> B["bootstrap.php"]
  B --> C["src/Cms"]
  C --> H["src/Http"]
  C --> CFG["config/routes.php"]
  P["src/Panel"] --> F["src/Form"]
  P --> V["views/panel.php"]
  V --> UI["panel/src"]
```

## Essayer
Aucune commande documentée. Ce dépôt est le noyau : le README renvoie vers les dépôts Starterkit ou Plainkit.

## Coût et pièges
Kirby n'est pas un logiciel libre : essai gratuit en local ou serveur de test, licence à acheter pour la mise en production. Il faut PHP.

## Ce que ce n'est pas
Pas un projet open source malgré le code public. Ce n'est pas un point de départ de site : le dossier contient seulement l'application cœur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : CMS web en PHP à licence payante, hors du champ data et MLOps.

