# apache/hudi

> **Open table format** for lakehouses, with updates and incremental reads.

## The problem
Parquet files on object storage handle neither updates, deletes nor transactions. Reprocessing whole partitions is expensive.

## What it actually does
Writes tables with atomic commits, indexed upserts and deletes, a timeline and schema evolution. Offers snapshot, incremental, CDC and time travel queries. Compaction, cleaning and clustering are managed from Spark or Flink, with sync to catalogs.

## How it is wired
```mermaid
flowchart TD
  SPK["hudi-spark-datasource"] --> CCM["hudi-client-common"]
  FLK["hudi-flink-datasource"] --> CCM
  KAF["hudi-kafka-connect"] --> CCM
  UTL["hudi-utilities"] --> CCM
  CCM --> COM["hudi-common timeline"]
  CCM --> SYN["hudi-sync"]
```

## Trying it
```bash
git clone https://github.com/apache/hudi.git && cd hudi
mvn clean package -DskipTests -Dspark3.5 -Dflink2.2
```

## Cost and gotchas
Free, but you need Java 11 or 17, Maven and a Spark or Flink cluster. With Spark 3.3 and 3.4, reading ZSTD may leak memory. More than 3,000 open issues.

## What it is not
It is neither a warehouse nor a standalone query engine. It is oversized for a few gigabytes.

## Alternatives
None named as a replacement; Apache XTable is only cited for catalog sync.

## For you
Worth knowing if your training pipelines consume change streams on a lake; too heavy for a modest project.
