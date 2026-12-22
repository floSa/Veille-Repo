---
schema: 1
depot: carob-data/carob
source_readme_sha: 9ddd82eb3acab0da
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence copyleft]
verdict: surveiller
---

# carob-data/carob

> **Chaîne ETL en R** qui standardise des données de recherche agricole, pour analystes et modélisateurs.

## Le problème
Les essais et enquêtes agricoles utilisent des formats, noms de variables et unités différents.
On ne peut pas les agréger tels quels.

## Ce que ça fait vraiment
Un script R par jeu de données le convertit selon le standard terminag.
Les jeux standardisés sont agrégés en collections plus grandes, pour l'analyse prédictive.
Les données sous licence CC se téléchargent sur carob-data.org ou avec le paquet caramba.

## Comment c'est branché
```mermaid
flowchart TD
  TPL["scripts/_template.R"] --> AGR["scripts/agronomy"]
  TPL --> CAS["scripts/varieties_cassava"]
  TODO["scripts/_todo"] --> AGR
  BSH["build_carob.sh"] --> CAS
  REFS["references/"] --> DOCS["docs/_build"]
  AGR --> T2["tier2/"]
```

## Essayer
```bash
# commandes R données par le README
remotes::install_github("carob-data/carobiner")
ff <- carobiner::make_carob(path)
```

## Coût et pièges
R requis. Code en GPL-3.0 ; la licence des données dépend de chaque source.

## Ce que ce n'est pas
Ce n'est pas un modèle de prédiction.
Toutes les données ne sont pas téléchargeables librement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller pour un projet ML agricole : des données tabulaires déjà harmonisées, inutiles hors de ce domaine.

