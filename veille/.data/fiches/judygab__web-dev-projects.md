---
schema: 1
depot: judygab/web-dev-projects
source_readme_sha: c6564affd38c9553
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [matière insuffisante, dernier commit ancien]
verdict: ignorer
---

# judygab/web-dev-projects

> **Recueil** de petits projets web en React, chacun autonome, pour apprendre par l'exemple.

## Le problème
Un débutant manque d'exemples complets et courts à lire.
Le README ne précise pas davantage l'intention.

## Ce que ça fait vraiment
Le README ne contient que le titre.
D'après le code, chaque projet a son `package.json` et son dossier `src`.
Deux ont un serveur Node : commande de repas et portfolio.

## Comment c'est branché
```mermaid
flowchart TD
  G["README.md"] --> F["food-ordering-app/src"]
  G --> P["personal-portfolio/src"]
  G --> R["react-form/src"]
  F --> S["food-ordering-app/server/index.js"]
  S --> D["food-ordering-app/server/db.config.js"]
  P --> PS["personal-portfolio/server.js"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Node est nécessaire, et l'application de repas suppose une base de données non documentée.
Aucun push depuis juillet 2024 : dépendances probablement datées.

## Ce que ce n'est pas
Ni un tutoriel expliqué ni un modèle prêt à déployer.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : exercices front-end sans documentation, sans lien avec la donnée ou le ML.

