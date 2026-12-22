# hypermodeinc/ristretto

> **A concurrent in-memory cache for Go**, with cost-based eviction.

## The problem
A cache shared between many goroutines suffers from contention and often keeps the wrong entries.

## What it actually does
TinyLFU admission and SampledLFU eviction, with a cost per item.
Reads go through batched buffers; consistency is eventual.
Optional metrics give throughput and hit rate.

## How it is wired
```mermaid
flowchart TD
  cache["cache.go"] --> store["store.go"]
  cache --> ring["ring.go"]
  cache --> pol["policy.go"]
  pol --> sketch["sketch.go"]
  store --> ttl["ttl.go"]
  sim["sim/sim.go"] --> cache
```

## Trying it
```bash
go get github.com/dgraph-io/ristretto/v2
```

## Cost and gotchas
Free; Go 1.21 or higher. A `Set` on a new key may be dropped, and you need `Wait()` before reading back immediately.

## What it is not
It is not a distributed cache: a single process.
It is not persistent storage.

## Alternatives
No alternative named in the README.

## For you
Ignore if your services are in Python; keep in mind for a Go inference or feature service.
