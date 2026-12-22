# apache/iceberg-rust

> **Rust implementation** of Apache Iceberg, for reading and writing tables from a native program.

## The problem
The Iceberg table format was mainly accessible through JVM engines.
A Rust service needed a native library to access it.

## What it actually does
The `iceberg` crate implements the table format; other crates add the REST, Glue, HMS, SQL and S3 Tables catalogs.
Separate crates handle storage through OpenDAL and a Moka cache, and Python bindings exist.
Databend, RisingWave, Lakekeeper and Spice.ai are among its users.

## How it is wired
```mermaid
flowchart TD
  core["crates/iceberg"] --> cat["crates/catalog"]
  core --> sto["crates/storage"]
  ex["crates/examples"] --> core
  py["bindings/python"] --> core
  dev["dev/ docker-compose"] --> cat
```

## Trying it
No command documented in the README; the crates are published on crates.io.

## Cost and gotchas
Free; you need the Rust toolchain and, depending on the catalog, an external service (Glue, HMS, REST) with its bill.
Feature coverage is partial: check the status page before relying on a feature. 442 open issues.

## What it is not
It is neither a query engine nor a server catalog.
It is not the reference Java implementation, and the README does not promise parity.

## Alternatives
- Lakekeeper: an Iceberg REST catalog, if you want the server rather than the library.

## For you
Follow it closely in data engineering, since it opens Iceberg to Rust and Python services without a JVM, but check the features you need.
