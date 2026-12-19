# neo4j/neo4j

> Graph database with a query language and ACID transactions, for application developers.

## The problem
Complex relationships (networks, recommendations) are cumbersome to model and query in relational tables.

## What it actually does
Stores nodes and relationships, accessible through the Bolt protocol and an HTTP query API. A query router and an execution engine process transactions. This repository is the Community edition; the Enterprise edition contains closed components absent from here.

## How it is wired
```mermaid
flowchart TD
  CL["Database client"] --> BOLT["Bolt server BoltServer.java"]
  CL --> API["HTTP query API"]
  API --> TX["API transactions"]
  BOLT --> NEG["Protocol negotiation"]
  RT["Query router"] --> QE["Query engine"]
  QE --> GS["Graph database"]
```

## Trying it
```bash
mvn clean install -DskipTests -T1C
cd packaging/standalone/target
bin/neo4j-admin server start
```

## Cost and gotchas
Build: Maven 3.9.11+, JDK 21, `MAVEN_OPTS="-Xmx2048m"`, an open-files limit of at least 40K. The managed Aura service has a free tier with no card, beyond which it is paid; the Enterprise edition requires a commercial license.

## What it is not
Not the whole Neo4j offering: Enterprise features are not in this repository. GPL-3.0 license. Java is not in the prerequisites list: it is required to build.

## Alternatives
Neo4j Aura: a managed version of the same engine, with nothing to install.

## For you
Keep an eye on it: a graph is useful for knowledge graphs or GraphRAG, but adopting the engine on its own is not urgent.
