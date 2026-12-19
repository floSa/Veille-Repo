# ClickHouse/clickhouse-java

> Official Java client and JDBC driver for the ClickHouse database, for JVM applications.

## The problem
Querying ClickHouse from a Java or JVM application with an API or the JDBC standard.

## What it actually does
The client talks to the database over HTTP; the JDBC driver builds on this API. Two generations: `client-v2` and `jdbc-v2` replace the v1 versions. LZ4 compression, HTTPS, mTLS, authenticated proxy, named parameters, retry on failure, session roles. An R2DBC driver is also available.

## How it is wired
Simplified diagram based on the sheet, no diagram provided.
```mermaid
flowchart LR
  A["Application Java"] --> C["client-v2"]
  A --> J["clickhouse-jdbc (jdbc-v2)"]
  J --> C
  C -->|"HTTP"| S["Serveur ClickHouse"]
  R["clickhouse-r2dbc"] --> S
```

## Trying it
No documented command: the artifacts `com.clickhouse:client-v2` and `com.clickhouse:clickhouse-jdbc` are fetched from Maven Central.

## Cost and gotchas
Free, Apache-2.0. A ClickHouse server is required, in Cloud or self-hosted. v1 is to be deprecated and some JDBC classifiers are removed in 0.9.0. The v2 client has no load balancing or server discovery.

## What it is not
Not the database itself nor a Python client. The v1 client's failover does not exist in v2 (a failing endpoint is quarantined for 30 s).

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: useful if you feed or read ClickHouse from the JVM (Spark, Flink); otherwise a Python client is enough.
