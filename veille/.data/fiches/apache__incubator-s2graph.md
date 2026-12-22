---
schema: 1
depot: apache/incubator-s2graph
source_readme_sha: 7adf796ff5d3efbc
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: fondation
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# apache/incubator-s2graph

> **Base de graphes transactionnelle** sur HBase, avec API REST et TinkerPop, pour développeurs backend.

## Le problème
Stocker et interroger à grande échelle des relations (amis, clics, publications) en temps réel.
Les parcours à plusieurs sauts coûtent cher sans moteur adapté.

## Ce que ça fait vraiment
Expose arêtes et sommets par REST, GraphQL ou Gremlin, via `S2Graph.scala`.
Écrit dans HBase, RocksDB ou une base JDBC, avec les métadonnées en H2 ou MySQL.
Des jobs Spark alimentent le graphe en lot ou calculent des top-K depuis Kafka.
Plusieurs fonctions TinkerPop manquent (transactions, Computer).

## Comment c'est branché
```mermaid
flowchart TD
  A["s2http/.../http/Server.scala"] --> B["s2core/.../S2Graph.scala"]
  C["s2graphql/.../GraphQLServer.scala"] --> B
  D["s2jobs/.../JobLauncher.scala"] --> B
  B --> E["s2core/.../storage/Storage.scala"]
  E --> F["AsynchbaseStorage.scala"]
  E --> G["RocksStorage.scala"]
  E --> H["JdbcStorage.scala"]
```

## Essayer
```bash
sbt package
sh bin/start-s2graph.sh
curl -XGET localhost:9000/graphs/getService/KakaoFavorites
```

## Coût et pièges
Gratuit. Il faut JDK 8 et SBT ; HBase est testé seulement en 0.98 à 1.2.
La latence des parcours Gremlin fins est jugée très élevée par le README lui-même.

## Ce que ce n'est pas
Ce n'est pas un projet vivant : dépôt archivé, dernier push en 2020, documentation d'index et de cache jamais rédigée.
La partie OLAP était annoncée comme en développement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour tout nouveau projet, car le dépôt est archivé et lié à des versions anciennes de HBase ; seul le modèle de données mérite un coup d'œil.

