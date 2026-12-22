# valkey-io/valkey-swift

> **A Swift client** for Valkey, standalone or cluster.

## The problem
Talking to Valkey from Swift requires handling the protocol, the connection pool and cluster routing.

## What it actually does
Sends typed commands, pipelined or in MULTI/EXEC transactions.
Leases connections from a pool and encodes in RESP3.
Routes keys by slot in a cluster and follows topology changes.
Handles Pub/Sub on a dedicated connection, and Sentinel.

## How it is wired
```mermaid
flowchart TD
  app["Application"] --> client["ValkeyClient.swift"]
  app --> cluster["ValkeyClusterClient.swift"]
  client --> node["ValkeyNodeClient.swift"]
  cluster --> node
  node --> pool["ConnectionPool.swift"]
  pool --> enc["ValkeyCommandEncoder.swift"]
  enc --> server["Serveur Valkey"]
```

## Trying it
No command documented; the README only shows Swift code.

## Cost and gotchas
You need a Valkey server (or Redis up to 7.2.4) and must launch `run()` as a background task.
In a cluster, a transaction requires keys in the same slot.

## What it is not
Not a Valkey server.
Compatibility with recent Redis versions is not guaranteed.

## Alternatives
None cited in the README.

## For you
Skip: useful only for server code in Swift, which is rare in data or MLOps.
