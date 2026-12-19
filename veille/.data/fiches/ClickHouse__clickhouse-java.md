---
schema: 1
depot: ClickHouse/clickhouse-java
source_readme_sha: fc82737db10f9969
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# ClickHouse/clickhouse-java

> Client Java et pilote JDBC officiels de la base ClickHouse, pour applications JVM.

## Le problème
Interroger ClickHouse depuis une application Java ou JVM avec une API ou le standard JDBC.

## Ce que ça fait vraiment
Le client communique avec la base par HTTP ; le pilote JDBC s'appuie sur cette API. Deux générations : `client-v2` et `jdbc-v2` remplacent les versions v1. Compression LZ4, HTTPS, mTLS, proxy authentifié, paramètres nommés, reprise sur échec, rôles de session. Pilote R2DBC aussi disponible.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Application Java"] --> C["client-v2"]
  A --> J["clickhouse-jdbc (jdbc-v2)"]
  J --> C
  C -->|"HTTP"| S["Serveur ClickHouse"]
  R["clickhouse-r2dbc"] --> S
```

## Essayer
Aucune commande documentée : les artefacts `com.clickhouse:client-v2` et `com.clickhouse:clickhouse-jdbc` se récupèrent sur Maven Central.

## Coût et pièges
Gratuit, Apache-2.0. Il faut un serveur ClickHouse, en Cloud ou auto-hébergé. La v1 doit être dépréciée et certains classifieurs JDBC sont retirés en 0.9.0. Le client v2 n'a ni répartition de charge ni découverte de serveurs.

## Ce que ce n'est pas
Pas la base elle-même ni un client Python. Le failover du client v1 n'existe pas en v2 (mise en quarantaine de 30 s d'un point d'accès défaillant).

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile si tu alimentes ou lis ClickHouse depuis la JVM (Spark, Flink) ; sinon un client Python suffit.

