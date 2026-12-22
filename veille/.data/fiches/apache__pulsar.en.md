# apache/pulsar

> **Distributed publish-subscribe messaging platform**, for data streaming teams.

## The problem
Numerous streams require ordering, persistence and isolation between teams.

## What it actually does
Brokers manage topics and queues, with persistent storage and cold archiving.
Multi-tenant, authentication, quotas and geo-replication.
Functions and connectors process the streams.

## How it is wired
```mermaid
flowchart TD
  CL["pulsar-client"] --> PX["pulsar-proxy"]
  PX --> BR["pulsar-broker"]
  CL --> BR
  BR --> ML["managed-ledger"]
  ML --> TS["tiered-storage"]
  BR --> MD["pulsar-metadata"]
  IO["pulsar-io"] --> FN["pulsar-functions"]
  FN --> BR
```

## Trying it
```bash
./gradlew assemble
bin/pulsar standalone
./gradlew docker
```

## Cost and gotchas
Real requirement: JDK 21 or later to compile, brokers and BookKeeper to operate. Memory use is substantial by nature, with no figure in the README.

## What it is not
Not an analytical database.
Not lightweight for a few messages a day.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: relevant for multi-team real-time pipelines, oversized otherwise.
