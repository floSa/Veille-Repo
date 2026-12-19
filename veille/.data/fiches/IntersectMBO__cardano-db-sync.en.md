# IntersectMBO/cardano-db-sync

> Service that follows the Cardano blockchain and writes it to PostgreSQL so the chain can be queried in SQL.

## The problem
Reading a blockchain's history node by node is slow; you want SQL queries over blocks, transactions and balances.

## What it actually does
Connects to a local `cardano-node` through a Unix socket, fetches blocks, maintains its ledger state and inserts the data into a normalized PostgreSQL database, intended for read-only access. Components: `cardano-db` (schema), `cardano-db-tool` (migrations) and `cardano-db-sync`. It handles chain rollbacks.

## How it is wired
```mermaid
flowchart TD
  N["Cardano Node"] --> S["Unix Domain Socket"]
  S --> CS["Chain Sync Protocol"]
  CS --> DBS["Cardano DB Sync"]
  DBS --> ERA["Era-specific Handlers"]
  ERA --> DBI["Database Interface"]
  DBI --> PG["PostgreSQL Database"]
```

## Trying it
```bash
# Le README renvoie à doc/ : static binaries, Nix, compilation ou docker-compose
# (doc/docker.md), puis doc/running.md pour le lancement.
# Il demande de construire depuis le dernier tag de version, pas depuis master.
```

## Cost and gotchas
Mainnet: 64 GB of RAM, 4 cores, 700 GB of disk, 60,000 IOPS, a database of about 438 GB. A synchronized cardano-node is also required, which is a third-party service to run.

## What it is not
Not an end-user application: it is an infrastructure component for blockchain developers. The database does not store cryptographic signatures.

## Alternatives
No alternative named in the README.

## For you
Ignore: a very resource-hungry blockchain indexer, useful only for Cardano data analysis.
