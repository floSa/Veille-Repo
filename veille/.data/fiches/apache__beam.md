---
schema: 1
depot: apache/beam
source_readme_sha: 0ac806e97dcd67fd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/beam

> **Modèle unifié de pipelines batch et streaming, exécutables sur Flink, Spark ou Dataflow.**

## Le problème
Écrire deux fois la même logique, une pour le batch et une pour le flux, puis la réécrire en changeant de moteur.
La maintenance double.

## Ce que ça fait vraiment
On décrit un `Pipeline` de `PTransform` sur des `PCollection`, bornées ou non.
SDK Java, Python et Go ; un runner l'exécute en local, sur Flink, Spark, Dataflow, Jet ou Twister2.
Le code porte aussi des connecteurs comme BigQuery.

## Comment c'est branché
```mermaid
flowchart TD
  PY["pipeline.py"] --> RUN["PipelineRunner.java"]
  JAVA["Pipeline.java"] --> RUN
  RUN --> DIR["Direct runner"]
  RUN --> DF["Dataflow runner"]
  RUN --> FL["Flink runner"]
  RUN --> SP["Spark runner"]
  RUN --> RES["PipelineResult.java"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie aux guides de démarrage Java, Python et Go.

## Coût et pièges
En production, cluster Flink ou Spark à exploiter, ou facture Google Cloud Dataflow.
Abstraction à apprendre en plus du moteur choisi.

## Ce que ce n'est pas
Pas un moteur d'exécution distribué à lui seul.
Les runners ne sont pas forcément équivalents en fonctions.

## Alternatives
Aucune citée comme concurrente : Flink et Spark sont des backends.

## Pour toi
À surveiller : pertinent si tu partages une logique de features entre batch et temps réel, surtout sur Google Cloud.

