---
schema: 1
depot: rfordatascience/tidytuesday
source_readme_sha: a287d783c01ba373
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# rfordatascience/tidytuesday

> **Jeu de données réel publié chaque semaine pour s'entraîner à la manipulation et à la visualisation.**

## Le problème
Les jeux d'exercice classiques sont usés et trop propres. Trouver chaque semaine des données réelles et documentées prend du temps.

## Ce que ça fait vraiment
Chaque lundi, un nouveau jeu de données arrive avec sa source et un article associé, rangé par année dans `data/`. On l'exploite en R, Python ou Julia. Les contributeurs proposent des jeux via des guides dédiés, et un site Quarto présente le projet. Organisé par la Data Science Learning Community.

## Comment c'est branché
```mermaid
flowchart TD
  idea["dataset_idea.md"] --> pr["pr_instructions.md"]
  pr --> review["dataset_review.md"]
  review --> data["data/2026"]
  data --> readme["README.md"]
  readme --> ann["dataset_announcements.md"]
  quarto["_quarto.yml"] --> idx["index.qmd"]
```

## Essayer
Aucune commande documentée dans le README : suivre les instructions de la publication hebdomadaire ou télécharger les données depuis GitHub.

## Coût et pièges
Gratuit, sous licence CC0-1.0 pour le dépôt. La provenance varie d'une semaine à l'autre : vérifier la source avant tout réemploi sérieux.

## Ce que ce n'est pas
Pas un jeu de référence pour évaluer des modèles. Le README déconseille d'en tirer des conclusions causales.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À garder sous la main pour des démos, des formations ou des tests de pipelines : des données réelles, variées, et en domaine public.

