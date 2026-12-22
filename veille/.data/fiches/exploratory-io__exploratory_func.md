---
schema: 1
depot: exploratory-io/exploratory_func
source_readme_sha: 56bafdcc3c755db6
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# exploratory-io/exploratory_func

> **Paquet R de fonctions** d'analyse et de préparation pour l'outil Exploratory.

## Le problème
Enchaîner import, modélisation et tests statistiques dans un cadre tidy demande beaucoup de code de liaison.

## Ce que ça fait vraiment
Importe des données (Google Sheets, S3, Presto), construit des modèles (linéaire, XGBoost, CHAID) et lance des analyses (k-means, Prophet, ANCOVA). Des tests `testthat` couvrent le paquet.

## Comment c'est branché
```mermaid
flowchart TD
  S3["R/aws_s3.R"] --> IMP["R/importer.R"]
  PRE["R/presto.R"] --> IMP
  IMP --> BM["R/build_model.R"]
  BM --> XGB["build_xgboost.R"]
  IMP --> KM["R/kmeans.R"]
  TEST["tests/testthat"] --> BM
```

## Essayer
```r
install.packages("devtools")
devtools::install_github("exploratory-io/exploratory_func")
library(exploratory)
```

## Coût et pièges
Gratuit, mais il faut R et une installation depuis GitHub. Licence non reconnue par GitHub.

## Ce que ce n'est pas
Ce n'est pas l'application Exploratory elle-même, et le README ne documente pas les fonctions.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf usage d'Exploratory : documentation trop mince face aux paquets R établis.

