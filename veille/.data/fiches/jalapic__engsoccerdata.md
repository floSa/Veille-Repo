---
schema: 1
depot: jalapic/engsoccerdata
source_readme_sha: bda9e9fcebe0b2a6
ecrite_le: 2026-12-22
nature: dataset
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, licence à clauses commerciales]
verdict: surveiller
---

# jalapic/engsoccerdata

> **Paquet R de résultats historiques de football anglais et européen depuis 1871.**

## Le problème
Des résultats sportifs sur un siècle, propres et homogènes, sont longs à rassembler soi-même.

## Ce que ça fait vraiment
Fournit des jeux de matchs : Angleterre depuis 1888, FA Cup depuis 1871, plusieurs championnats européens, MLS.
Des fonctions calculent classements, confrontations et scores.
MLS, Afrique du Sud et coupes s'arrêtent autour de 2016-2017.

## Comment c'est branché
```mermaid
flowchart TD
  CS["data-raw CSV"] --> MU["munge/england_munge.R"]
  MU --> RD["data rda"]
  RD --> MT["maketable.R"]
  RD --> GB["games_between.R"]
  CU["england_current.R"] --> RD
```

## Essayer
```bash
# dans R
# library(devtools); install_github("jalapic/engsoccerdata")
```

## Coût et pièges
Gratuit pour un usage non commercial seulement, avec citation demandée. Ignore la solution du README qui désactive la vérification SSL.

## Ce que ce n'est pas
Ce n'est pas un flux en direct ni une donnée certifiée : l'auteur n'a pas terminé ses vérifications. La couverture est inégale selon les compétitions.

## Alternatives
- footballcsv/en-england : source de données citée, en CSV.

## Pour toi
À surveiller comme jeu d'exercice pour des modèles de séries ou de prévision sportive, hors usage commercial.

