# apache/accumulo

> **Sorted, distributed key/value store** on top of Hadoop, for large volumes on a cluster.

## The problem
Storing and reading back very large sorted datasets exceeds a single machine.
HDFS alone offers no key-based access.

## What it actually does
Data is split into tablets, assigned by a manager and served by tablet servers.
HDFS provides storage and ZooKeeper consensus.
Clients, a shell and a MapReduce integration access it, with a monitoring interface.

## How it is wired
```mermaid
flowchart TD
  SH["shell/"] --> CORE["core/src"]
  MR["hadoop-mapreduce/"] --> CORE
  CORE --> BASE["server/base"]
  BASE --> MGR["server/manager"]
  BASE --> TS["server/tserver"]
  BASE --> MON["server/monitor"]
  MINI["minicluster/"] --> BASE
```

## Trying it
```bash
mvn package
```
Add `-DskipTests` to skip the tests.

## Cost and gotchas
Free, but you have to operate an HDFS and ZooKeeper cluster, with Java and Maven. The software contains cryptography subject to export rules.

## What it is not
Not a relational database nor an embedded one.
Without existing Hadoop infrastructure, the operating cost is disproportionate.

## Alternatives
None cited in the README.

## For you
Keep an eye on it only if your data platform already runs on Hadoop, otherwise the cluster to maintain weighs too much.
