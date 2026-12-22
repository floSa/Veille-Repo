# OpenTenBase/TXSQL

> **MySQL 8.0.30 branch** from Tencent Cloud, geared to transactions and enterprise use.

## The problem
On large tables, schema changes and deletions disrupt production. Concurrency on the same rows slows commits.

## What it actually does
According to the README, it adds online column changes, asynchronous dropping of large tables and parallel DDL. It also offers transparent column encryption and compression, and undo-based flashback. The claimed gains are not backed by a measurement published here.

## How it is wired
```mermaid
flowchart TD
  client["client/"] --> router["router/src"]
  router --> sql["sql/"]
  sql --> par["sql/parallel_execution"]
  sql --> inno["storage/innobase"]
  repl["plugin/group_replication"] --> sql
  test["mysql-test/suite"] --> sql
```

## Trying it
```bash
sh build.sh
```

## Cost and gotchas
Compilation from source with gcc 10 or later. The licence is not identified by GitHub, read it before use.

## What it is not
It is not a managed MySQL or an analytical database: it is a server to compile and operate yourself.

## Alternatives
None named in the README.

## For you
Skip: compiling and maintaining a derived MySQL is not justified for ordinary data needs.
