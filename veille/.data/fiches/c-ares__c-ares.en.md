# c-ares/c-ares

> **Asynchronous DNS resolver in C**, for network applications with parallel queries.

## The problem
The system's DNS resolution blocks and is poorly suited to parallel queries.

## What it actually does
Sends non-blocking DNS queries, several in parallel.
Handles a per-system event loop, caching and local configuration.
Compiles as C89 on many systems; fuzzed by OSS Fuzz and shipped with signatures.

## How it is wired
```mermaid
flowchart TD
  AR["include/ares.h"] --> QU["ares_query.c"]
  QU --> SN["ares_send.c"]
  SN --> CN["ares_conn.c"]
  CN --> PA["ares_dns_parse.c"]
  SN --> QC["ares_qcache.c"]
  SC["ares_sysconfig.c"] --> QU
```

## Trying it
```bash
gpg -v --verify c-ares-1.29.0.tar.gz.asc c-ares-1.29.0.tar.gz
```
Building is described in INSTALL.md.

## Cost and gotchas
Free, MIT. Import the maintainers' keys before verifying archives.

## What it is not
Not a DNS server nor a full recursive resolver: a client resolver.
Not a Python library.

## Alternatives
No alternative named in the README.

## For you
Skip unless you write network code in C: it is a low-level building block your tools already embed without you having to touch it.
