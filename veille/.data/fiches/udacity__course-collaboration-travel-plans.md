---
schema: 1
depot: udacity/course-collaboration-travel-plans
source_readme_sha: d7367b19ab4f57a0
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence non déclarée, dernier commit ancien, matière insuffisante]
verdict: ignorer
---

# udacity/course-collaboration-travel-plans

> **Dépôt d'exercice** d'un cours Udacity sur la collaboration Git, autour de destinations de voyage.

## Le problème
Apprendre à contribuer avec Git demande un dépôt sur lequel s'entraîner.
Le README ne dit rien de plus.

## Ce que ça fait vraiment
Une page `index.html` avec une feuille de style liste des destinations à visiter.
Le dossier JavaScript ne contient qu'un fichier vide.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> IDX["index.html"]
  IDX --> CSS["css/app.css"]
  IDX --> JS["js/.gitkeep"]
  GI[".gitignore"] --> IDX
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit. Aucune licence déclarée, donc pas de droit de réutilisation explicite.

## Ce que ce n'est pas
Pas une application de voyage utilisable. Les étoiles et les tickets ouverts viennent vraisemblablement des étudiants du cours.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car c'est un support d'exercice sans code ni méthode à réutiliser.

