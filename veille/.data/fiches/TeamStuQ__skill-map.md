---
schema: 1
depot: TeamStuQ/skill-map
source_readme_sha: c126678c5624e466
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à clauses commerciales, dernier commit ancien]
verdict: ignorer
---

# TeamStuQ/skill-map

> **Cartes de compétences en chinois** par métier de l'informatique, pour orienter son apprentissage.

## Le problème
On ne sait pas quelles notions apprendre, ni dans quel ordre, pour un métier technique.

## Ce que ça fait vraiment
Un fichier Markdown par domaine (machine learning, big data, DevOps, langages) avec cartes mentales en images.
Un tableau du README renvoie vers chaque carte et des ressources.
Une petite page web permet de les parcourir.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md"] --> ML["data/map-MachineLearning.md"]
  R --> DV["data/map-DevOps.md"]
  R --> PY["data/map-DevLang-Python.md"]
  X["xmind/"] --> P["Preview PNG"]
  P --> R
  G["gulpfile.js"] --> H["index.html"]
```

## Essayer
Aucune commande documentée : lire les fichiers sur GitHub.

## Coût et pièges
CC-BY-NC-SA 4.0 : réutilisation commerciale soumise à autorisation. Dernier push début 2023.

## Ce que ce n'est pas
Pas un cours ni un parcours validé : chaque carte reflète l'avis de son auteur.
Contenu daté.

## Alternatives
non documenté

## Pour toi
À ignorer : cartes anciennes et en chinois, peu utiles face à l'évolution rapide de l'IA.

