---
schema: 1
depot: apache/hudi
source_readme_sha: d169feac07b89b89
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [service tiers, beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/hudi

> **Format de table ouvert** pour lakehouse, avec mises à jour et lectures incrémentales.

## Le problème
Des fichiers Parquet sur stockage objet ne gèrent ni mises à jour ni suppressions ni transactions. Retraiter des partitions entières coûte cher.

## Ce que ça fait vraiment
Écrit des tables avec commits atomiques, upserts et suppressions indexées, timeline et évolution de schéma. Propose requêtes instantanées, incrémentales, CDC et voyage dans le temps. Compaction, nettoyage et clustering sont gérés depuis Spark ou Flink, avec synchronisation vers les catalogues.

## Comment c'est branché
```mermaid
flowchart TD
  SPK["hudi-spark-datasource"] --> CCM["hudi-client-common"]
  FLK["hudi-flink-datasource"] --> CCM
  KAF["hudi-kafka-connect"] --> CCM
  UTL["hudi-utilities"] --> CCM
  CCM --> COM["hudi-common timeline"]
  CCM --> SYN["hudi-sync"]
```

## Essayer
```bash
git clone https://github.com/apache/hudi.git && cd hudi
mvn clean package -DskipTests -Dspark3.5 -Dflink2.2
```

## Coût et pièges
Gratuit, mais il faut Java 11 ou 17, Maven et un cluster Spark ou Flink. Avec Spark 3.3 et 3.4, lire du ZSTD peut fuir de la mémoire. Plus de 3 000 issues ouvertes.

## Ce que ce n'est pas
Ce n'est pas un entrepôt ni un moteur de requêtes autonome. Il est démesuré pour quelques gigaoctets.

## Alternatives
Aucune nommée comme remplaçante ; Apache XTable n'est cité que pour la synchronisation de catalogue.

## Pour toi
À connaître si tes pipelines d'entraînement consomment des flux de changements sur un lac ; pour un projet modeste, trop lourd.

