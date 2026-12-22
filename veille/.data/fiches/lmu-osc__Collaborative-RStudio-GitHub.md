---
schema: 1
depot: lmu-osc/Collaborative-RStudio-GitHub
source_readme_sha: 933870b4f61f323f
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# lmu-osc/Collaborative-RStudio-GitHub

> **Tutoriel Quarto de collaboration** avec Git, GitHub et RStudio, pour chercheurs débutants.

## Le problème
Fork, commit et pull request restent abstraits sans un projet partagé pour s'exercer.

## Ce que ça fait vraiment
Guide pas à pas du fork à la mise à jour depuis le dépôt d'origine.
Chaque participant ajoute un fichier de paramètres d'un oiseau imaginaire.
Un document agrège ensuite toutes les contributions fusionnées dans un graphique.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.qmd"] --> FORK["fork"]
  FORK --> CLONE["clone"]
  CLONE --> COMMIT["commit"]
  COMMIT --> PAR["params/params-tmpl.R"]
  COMMIT --> MERGE["push puis merge"]
  MERGE --> PLOT["plot-trait-evolution.qmd"]
```

## Essayer
Aucune commande documentée dans le README : les étapes sont dans le tutoriel.

## Coût et pièges
Compte GitHub, RStudio et Git nécessaires. Licence CC-BY-SA-4.0 : partage à l'identique.

## Ce que ce n'est pas
Ce n'est pas un cours avancé de Git.
Ce n'est pas l'introduction à Git, qui le précède.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer si tu maîtrises Git ; utile seulement pour former des collègues qui travaillent en R.

