# NLnetLabs/unbound

> Recursive, validating, caching **DNS resolver**, for system and network administrators.

## The problem
Relying on a provider's resolver exposes your queries and does not guarantee DNSSEC validation.

## What it actually does
Resolves queries recursively and caches the answers.
Validates answers with DNSSEC.
Can use libevent for a large number of outgoing ports.
An example configuration file is provided.

## How it is wired
```mermaid
flowchart TD
  D["daemon/unbound.c"] --> W["daemon/worker.c"]
  W --> L["listen_dnsport.c"]
  W --> M["services/mesh.c"]
  M --> IT["iterator.c"]
  IT --> OUT["outside_network.c"]
  IT --> VAL["validator.c"]
  M --> CACHE["cache/dns.c"]
```

## Trying it
```bash
./configure && make && make install
```

## Cost and gotchas
Free, under BSD. You need a C toolchain, OpenSSL and libexpat, plus flex and bison when building from source. Configuration is documented in `unbound.conf(5)`.

## What it is not
It is not an authoritative DNS server for your zones. It is not a ready-made ad blocker.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you manage a cluster's network infrastructure; the topic is system administration.
