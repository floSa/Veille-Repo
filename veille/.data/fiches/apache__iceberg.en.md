# apache/iceberg

> **Table format** for large analytical volumes shared between Spark, Trino or Flink.

## The problem
Loose Parquet files offer neither safe concurrent writes nor SQL table guarantees.

## What it actually does
The engine resolves a table in a catalog, plans through the metadata, reads or writes, then commits a snapshot.
Supports Parquet, ORC and Avro, with Spark, Flink and Hive modules.
This repository is the reference Java implementation; the specification is stable.

## How it is wired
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

## Trying it
```bash
./gradlew build -x test -x integrationTest
```

## Cost and gotchas
Building requires Java 17 or 21; tests require Docker. You need a catalog and storage at your expense.

## What it is not
Neither a query engine nor a database. For Python, it is another repository.

## Alternatives
apache/iceberg-python: PyIceberg, to work without a JVM.
apache/iceberg-rust: for a Rust project.

## For you
Adopt it as a lakehouse format: open, multi-engine and governed by a foundation; start with PyIceberg.
