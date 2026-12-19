# apache/cassandra

> Distributed partitioned-row database, queried in CQL, for large write volumes.

## The problem
A single database cannot sustain the required load and availability without spreading data across several machines.

## What it actually does
Rows are stored in tables with a mandatory primary key and automatically distributed among nodes, which repartition when a machine is added or removed. CQL looks like SQL, "without joins or subqueries, with collections". The code also shows secondary indexes (SAI, SASI), authentication and an Accord service.

## How it is wired
```mermaid
flowchart TD
  CQ["cqlsh Client"] --> QP["Query Processor"]
  APP["Application Client"] --> QP
  QP --> ST["Partitioned Storage"]
  QP --> RS["Query Results"]
  SS["Storage Service"] --> MSG["Node Messaging"]
  SS --> MD["Cluster Metadata"]
```

## Trying it
```bash
tar -zxvf apache-cassandra-$VERSION.tar.gz
cd apache-cassandra-$VERSION
bin/cassandra -f
bin/cqlsh
```

## Cost and gotchas
Free. Java (version in build.xml) and Python for cqlsh are required; they do not appear in the prerequisites list. A multi-node cluster requires operations work.

## What it is not
Not a relational database: no joins. The README's single-node mode is for testing, not production.

## Alternatives
No alternative named in the README.

## For you
Worth watching: relevant for data with very high write volume; for analytics or features, a simpler database is usually enough.
