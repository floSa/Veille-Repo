---
schema: 1
depot: brettwooldridge/HikariCP
source_readme_sha: 30b7444726d2f08d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# brettwooldridge/HikariCP

> **Pool de connexions JDBC** léger pour applications Java qui interrogent des bases.

## Le problème
Ouvrir une connexion à chaque requête coûte cher et sature la base.

## Ce que ça fait vraiment
Il maintient un pool réglable (taille, durée de vie, délais, keepalive) et détecte les fuites.
Les connexions sont rangées dans `ConcurrentBag` et rendues via des proxys générés.
Métriques Prometheus ou Micrometer ; pas de cache de requêtes, par choix.

## Comment c'est branché
```mermaid
flowchart TD
  C["HikariConfig.java"] --> D["HikariDataSource.java"]
  D --> P["HikariPool.java"]
  P --> B["ConcurrentBag.java"]
  B --> E["PoolEntry.java"]
  E --> X["ProxyConnection.java"]
  P --> M["IMetricsTracker.java"]
```

## Essayer
Aucune commande documentée : ajouter la dépendance Maven `com.zaxxer:HikariCP:7.1.0`.

## Coût et pièges
Java 11 ou plus. Configurer le keepalive TCP pour éviter un pool vide qui ne se rétablit pas. Horloge synchronisée NTP requise.

## Ce que ce n'est pas
Pas un ORM ni un cache de `PreparedStatement`.
Inutile hors de la JVM.

## Alternatives
non documenté

## Pour toi
À surveiller : référence à connaître si un service de données tourne sur la JVM ; en Python, hors sujet.

