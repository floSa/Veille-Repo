# apache/incubator-s2graph

> **Transactional graph database** on HBase, with REST API and TinkerPop, for backend developers.

## The problem
Storing and querying relationships (friends, clicks, posts) at large scale in real time.
Multi-hop traversals are costly without a suitable engine.

## What it actually does
Exposes edges and vertices through REST, GraphQL or Gremlin, via `S2Graph.scala`.
Writes to HBase, RocksDB or a JDBC database, with metadata in H2 or MySQL.
Spark jobs feed the graph in batch or compute top-K from Kafka.
Several TinkerPop features are missing (transactions, Computer).

## How it is wired
```mermaid
flowchart TD
  A["s2http/.../http/Server.scala"] --> B["s2core/.../S2Graph.scala"]
  C["s2graphql/.../GraphQLServer.scala"] --> B
  D["s2jobs/.../JobLauncher.scala"] --> B
  B --> E["s2core/.../storage/Storage.scala"]
  E --> F["AsynchbaseStorage.scala"]
  E --> G["RocksStorage.scala"]
  E --> H["JdbcStorage.scala"]
```

## Trying it
```bash
sbt package
sh bin/start-s2graph.sh
curl -XGET localhost:9000/graphs/getService/KakaoFavorites
```

## Cost and gotchas
Free. You need JDK 8 and SBT; HBase is only tested from 0.98 to 1.2.
The latency of fine-grained Gremlin traversals is judged very high by the README itself.

## What it is not
It is not a living project: repository archived, last push in 2020, index and cache documentation never written.
The OLAP part was announced as under development.

## Alternatives
None named in the README.

## For you
Skip for any new project, as the repository is archived and tied to old HBase versions; only the data model is worth a look.
