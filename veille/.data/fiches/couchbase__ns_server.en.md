# couchbase/ns_server

> Couchbase Server's **cluster management core**, written in Erlang, for its developers.

## The problem
A distributed database has to coordinate its nodes, its configuration and rebalancing.

## What it actually does
An Erlang OTP application on top of the Couchbase services.
Exposes the REST, CAPI and memcached APIs, handles authentication, topology and rebalancing.
Scripts can start several nodes on one machine.

## How it is wired
```mermaid
flowchart TD
  A["REST API"] --> CM["Cluster Manager"]
  A --> AU["Authentication"]
  CM --> TP["Topology Manager"]
  CM --> MD[("Cluster Metadata")]
  MC["Memcached Protocol"] --> KV["KV Service"]
  KV --> BS[("Bucket Storage")]
```

## Trying it
```bash
./build/cluster_run -n2
./build/cluster_connect --help
```

## Cost and gotchas
Erlang 25 required, built via the `couchbase/manifest` manifest and the root makefile.
Ports 8091, 11211 and 11212 must be free.

## What it is not
Not the full Couchbase Server: this repository does not build on its own.
The internal links of the diagram are partly uncertain.

## Alternatives
Not documented.

## For you
Skip it: to use Couchbase, install the server; this code is only for developing it.
