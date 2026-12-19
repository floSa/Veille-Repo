---
schema: 1
depot: neo4j/neo4j
source_readme_sha: 9327ec669a34af9b
ecrite_le: 2026-12-19
nature: service
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# neo4j/neo4j

> Base de données orientée graphe avec langage de requête et transactions ACID, pour développeurs d'applications.

## Le problème
Les relations complexes (réseaux, recommandations) sont lourdes à modéliser et à interroger en tables relationnelles.

## Ce que ça fait vraiment
Stocke nœuds et relations, accessibles par le protocole Bolt et une API HTTP de requêtes. Un routeur de requêtes et un moteur d'exécution traitent les transactions. Ce dépôt est l'édition Community ; l'édition Enterprise contient des composants fermés absents d'ici.

## Comment c'est branché
```mermaid
flowchart TD
  CL["Database client"] --> BOLT["Bolt server BoltServer.java"]
  CL --> API["HTTP query API"]
  API --> TX["API transactions"]
  BOLT --> NEG["Protocol negotiation"]
  RT["Query router"] --> QE["Query engine"]
  QE --> GS["Graph database"]
```

## Essayer
```bash
mvn clean install -DskipTests -T1C
cd packaging/standalone/target
bin/neo4j-admin server start
```

## Coût et pièges
Compilation : Maven 3.9.11+, JDK 21, `MAVEN_OPTS="-Xmx2048m"`, limite de fichiers ouverts d'au moins 40K. Le service géré Aura a une offre gratuite sans carte, la suite est payante ; l'édition Enterprise exige une licence commerciale.

## Ce que ce n'est pas
Pas toute l'offre Neo4j : les fonctions Enterprise ne sont pas dans ce dépôt. Licence GPL-3.0. Java n'existe pas dans la liste des prérequis : il est requis pour compiler.

## Alternatives
Neo4j Aura : version gérée du même moteur, sans rien installer.

## Pour toi
À surveiller : un graphe est utile pour des graphes de connaissances ou du GraphRAG, mais adopter le moteur seul n'est pas urgent.

