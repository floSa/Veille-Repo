---
schema: 1
depot: couchbase/ns_server
source_readme_sha: eaed6bf07db59123
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# couchbase/ns_server

> **Cœur de gestion de cluster** de Couchbase Server, écrit en Erlang, pour ses développeurs.

## Le problème
Une base distribuée doit coordonner ses nœuds, sa configuration et le rééquilibrage.

## Ce que ça fait vraiment
Application Erlang OTP au sommet des services Couchbase.
Expose les API REST, CAPI et memcached, gère authentification, topologie et rééquilibrage.
Des scripts permettent de lancer plusieurs nœuds sur une machine.

## Comment c'est branché
```mermaid
flowchart TD
  A["REST API"] --> CM["Cluster Manager"]
  A --> AU["Authentication"]
  CM --> TP["Topology Manager"]
  CM --> MD[("Cluster Metadata")]
  MC["Memcached Protocol"] --> KV["KV Service"]
  KV --> BS[("Bucket Storage")]
```

## Essayer
```bash
./build/cluster_run -n2
./build/cluster_connect --help
```

## Coût et pièges
Erlang 25 requis, construction via le manifeste `couchbase/manifest` et le makefile racine.
Les ports 8091, 11211 et 11212 doivent être libres.

## Ce que ce n'est pas
Pas Couchbase Server complet : ce dépôt ne se construit pas seul.
Les liens internes du schéma sont en partie incertains.

## Alternatives
Non documenté.

## Pour toi
À ignorer : pour utiliser Couchbase, installe le serveur ; ce code ne sert qu'à le développer.

