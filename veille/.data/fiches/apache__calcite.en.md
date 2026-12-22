# apache/calcite

> **Java framework** for SQL parsing, validation and optimisation, for those building an engine.

## The problem
Writing a SQL parser and optimiser for your own data source is a huge undertaking. Without a shared building block, every engine redoes it.

## What it actually does
Provides a SQL parser and validator, an optimiser with rules and cost functions, and a logical and physical algebra.
Translates SQL to algebra and back.
Adapters query Cassandra, Druid, Elasticsearch, MongoDB, Kafka or files in SQL.
It does not include data storage.

## How it is wired
```mermaid
flowchart TD
  BA["babel/src dialectes"] --> CO["core/src parseur et optimiseur"]
  SV["server/src DDL"] --> CO
  CO --> LQ["linq4j/src"]
  CA["cassandra/"] --> CO
  ES["elasticsearch/"] --> CO
  KF["kafka/"] --> CO
  FL["file/"] --> CO
```

## Trying it
No command documented in the README, which points to the project site.

## Cost and gotchas
Free. You need a Java and Gradle environment to build. Getting started requires understanding relational algebra and optimisation rules. Issue tracking goes through JIRA.

## What it is not
It is not a database: no storage is provided. It is not an end-user tool, but a building block to integrate into software.

## Alternatives
No alternative named in the README.

## For you
Worth knowing if you need to understand or build a federated SQL layer, since many data engines rest on this kind of block, but you will not use it day to day.
