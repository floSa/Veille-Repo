# apache/incubator-seata

> **Distributed transaction coordination** for Java microservices, aimed at backend teams.

## The problem
With one database per service, an operation spanning several services can end up half done.

## What it actually does
A coordinator (TC) tracks global transactions and drives commit or rollback.
The transaction manager delimits them, resource managers register the branches.
An XID identifier propagates along the calls.

## How it is wired
```mermaid
flowchart TD
  SP["spring/"] --> TX["integration-tx-api/"]
  TX --> C["core/"]
  RM["rm-datasource/"] --> C
  SG["saga/"] --> C
  C --> S["server/"]
  RM --> P["sqlparser/"]
```

## Trying it
No command documented: the README gives a Maven dependency (`org.apache.seata:seata-all`, version 2.5.0) and points to the guide.

## Cost and gotchas
Java required and a coordinator server to operate on top of the databases.
Project still incubating at Apache.

## What it is not
Not a message bus nor a task orchestrator.
It does not remove the cost of designing coherent services.

## Alternatives
No alternative named in the README.

## For you
Skip: a problem of transactional Java microservices, far from data and ML pipelines.
