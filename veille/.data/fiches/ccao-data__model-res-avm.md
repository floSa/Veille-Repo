---
schema: 1
depot: ccao-data/model-res-avm
source_readme_sha: 30607beacb2b56a6
ecrite_le: 2026-12-22
nature: modèle
deploiement: autre
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# ccao-data/model-res-avm

> **Modèle d'évaluation immobilière** LightGBM de l'assesseur du comté de Cook, entièrement documenté.

## Le problème
Estimer la valeur de logements invendus de façon juste et vérifiable par le public.

## Ce que ça fait vraiment
Pipeline en scripts R orchestrés par DVC : ingestion, entraînement avec validation croisée à origine glissante et réglage bayésien, estimation, évaluation (RMSE, MAPE, COD, PRD), valeurs SHAP, rapports Quarto et export. Les choix de modèle et de variables sont justifiés dans le README.

## Comment c'est branché
```mermaid
flowchart TD
  DVC["dvc.yaml"] --> ING["00-ingest.R"]
  ING --> TRN["01-train.R"]
  PAR["params.yaml"] --> TRN
  TRN --> ASS["02-assess.R"]
  ASS --> EVA["03-evaluate.R"]
  TRN --> INT["04-interpret.R"]
  EVA --> FIN["05-finalize.R"]
  INT --> FIN
```

## Essayer
Aucune commande dans l'extrait disponible : voir la section « Installation » et `dvc.yaml`.

## Coût et pièges
Code R avec DVC ; les données viennent d'Athena et S3, et l'envoi des résultats est réservé au personnel du CCAO. Licence AGPL-3.0, contraignante pour un service.

## Ce que ce n'est pas
Ce n'est pas un estimateur généraliste : variables et règles sont propres au comté de Cook. Les besoins matériels exacts sont absents de l'extrait lu.

## Alternatives
- XGBoost : testé par l'équipe, écarté faute de gestion native des catégories.
- CatBoost : également testé avant de retenir LightGBM.

## Pour toi
À surveiller comme étude de cas : la justification des choix, les métriques d'équité d'évaluation et le découpage DVC sont réutilisables même sans R.

