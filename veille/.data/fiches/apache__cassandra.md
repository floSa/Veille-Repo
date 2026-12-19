---
schema: 1
depot: apache/cassandra
source_readme_sha: 35adec9eb383d2a8
ecrite_le: 2026-12-19
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: []
verdict: surveiller
---

# apache/cassandra

> Base de données distribuée à lignes partitionnées, interrogée en CQL, pour gros volumes d'écritures.

## Le problème
Une base unique ne tient pas la charge ni la disponibilité demandées sans répartir les données sur plusieurs machines.

## Ce que ça fait vraiment
Les lignes sont rangées en tables à clé primaire obligatoire et réparties automatiquement entre les nœuds, qui se repartitionnent à l'ajout ou au retrait d'une machine. CQL ressemble à SQL, « sans jointures ni sous-requêtes, avec des collections ». Le code montre aussi des index secondaires (SAI, SASI), l'authentification et un service Accord.

## Comment c'est branché
```mermaid
flowchart TD
  CQ["cqlsh Client"] --> QP["Query Processor"]
  APP["Application Client"] --> QP
  QP --> ST["Partitioned Storage"]
  QP --> RS["Query Results"]
  SS["Storage Service"] --> MSG["Node Messaging"]
  SS --> MD["Cluster Metadata"]
```

## Essayer
```bash
tar -zxvf apache-cassandra-$VERSION.tar.gz
cd apache-cassandra-$VERSION
bin/cassandra -f
bin/cqlsh
```

## Coût et pièges
Gratuit. Java (version dans build.xml) et Python pour cqlsh sont requis ; ils ne figurent pas dans la liste des prérequis. Un cluster multi-nœuds demande de l'exploitation.

## Ce que ce n'est pas
Pas une base relationnelle : pas de jointures. Le mode un seul nœud du README sert à tester, pas à la production.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pertinent pour des données à très forte volumétrie d'écriture ; pour de l'analytique ou des features, une base plus simple suffit le plus souvent.

