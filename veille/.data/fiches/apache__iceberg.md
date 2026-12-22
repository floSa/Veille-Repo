---
schema: 1
depot: apache/iceberg
source_readme_sha: c2bbafebecdbd97a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: adopter
---

# apache/iceberg

> **Format de table** pour gros volumes analytiques partagés entre Spark, Trino ou Flink.

## Le problème
Des fichiers Parquet en vrac n'offrent ni écritures concurrentes sûres ni garanties de table SQL.

## Ce que ça fait vraiment
Le moteur résout une table dans un catalogue, planifie par les métadonnées, lit ou écrit, puis valide un instantané.
Supporte Parquet, ORC et Avro, avec modules Spark, Flink et Hive.
Ce dépôt est l'implémentation Java de référence ; la spécification est stable.

## Comment c'est branché
```mermaid
flowchart TD
  E(("Moteur")) --> CAT["Catalog.java"]
  CAT --> TB["Table.java"]
  TB --> CORE["core"]
  E --> SC["TableScan"]
  E --> TX["Transaction"]
  CORE --> IO["FileIO.java"]
  IO --> OS["Stockage objet"]
```

## Essayer
```bash
./gradlew build -x test -x integrationTest
```

## Coût et pièges
Compiler demande Java 17 ou 21 ; les tests exigent Docker. Il faut un catalogue et un stockage à ta charge.

## Ce que ce n'est pas
Ni un moteur de requêtes ni une base de données. Pour Python, c'est un autre dépôt.

## Alternatives
apache/iceberg-python : PyIceberg, pour travailler sans JVM.
apache/iceberg-rust : pour un projet Rust.

## Pour toi
Adopter comme format de lakehouse : ouvert, multi-moteur et gouverné par une fondation ; commencer par PyIceberg.

