---
schema: 1
depot: DataScienceSpecialization/courses
source_readme_sha: c80c4aaf9a400589
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# DataScienceSpecialization/courses

> Supports de cours de la spécialisation Data Science de Johns Hopkins sur Coursera.

## Le problème
Retrouver les supports des cours hors de la plateforme.

## Ce que ça fait vraiment
Un dossier par cours, neuf au total, avec des leçons en `index.Rmd`, `index.md` et `index.html`.
Les diapositives sont générées via des makefiles et des bibliothèques JavaScript partagées.

## Comment c'est branché
```mermaid
flowchart TD
  C1["01_DataScientistToolbox"] --> C2["02_RProgramming"]
  C2 --> C3["03_GettingData"]
  C3 --> C4["04_ExploratoryAnalysis"]
  C4 --> C8["08_PracticalMachineLearning"]
  C8 --> C9["09_DevelopingDataProducts"]
  MK["makefile et makepdf.js"] --> LB["libraries"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit à consulter, mais aucune licence déclarée : réutilisation non autorisée par défaut. Dernier push en 2021.

## Ce que ce n'est pas
Pas un cours à jour : le README annonce des supports en développement, figés depuis des années.
Pas un accès à la certification Coursera.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : bases en R anciennes, que ton niveau dépasse probablement.

