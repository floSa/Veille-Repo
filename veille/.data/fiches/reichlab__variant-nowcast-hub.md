---
schema: 1
depot: reichlab/variant-nowcast-hub
source_readme_sha: 06ac20e1f6c51fca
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

# reichlab/variant-nowcast-hub

> **Hub collaboratif de prévisions des variants SARS-CoV-2** aux États-Unis, pour équipes de modélisation.

## Le problème
Des modèles produits séparément ne se comparent pas sans cibles, formats et évaluation communs.

## Ce que ça fait vraiment
Collecte chaque semaine des fréquences de clades au format parquet, par État et par jour.
Valide les soumissions, puis les évalue après 90 jours (Brier et score d'énergie proposés).
Les données sont aussi publiées dans un bucket S3 public.

## Comment c'est branché
```mermaid
flowchart TD
  TK["hub-config/tasks.json"] --> MO["model-output"]
  MM["model-metadata"] --> SRC["src/"]
  MO --> SRC
  TS["target-data/time-series"] --> OR["oracle-output"]
  OR --> SCO["auxiliary-data/scores"]
  MO --> SCO
```

## Essayer
```bash
# code R donné par le README
library(hubData)
hub_bucket <- s3_bucket("covid-variant-nowcast-hub")
hub_con <- hubData::connect_hub(hub_bucket, file_format = "parquet", skip_checks = TRUE)
```

## Coût et pièges
Lecture avec R (hubData) ou Python (Polars). Le plan d'évaluation est annoncé comme encore en cours d'élaboration.

## Ce que ce n'est pas
Ce n'est pas un modèle de prévision.
Ce n'est pas un hub générique : il vise les variants aux États-Unis.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller pour son protocole : un exemple concret d'évaluation de prévisions probabilistes multi-équipes, à transposer.

