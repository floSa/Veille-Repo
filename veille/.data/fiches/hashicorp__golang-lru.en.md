# hashicorp/golang-lru

> Fixed-size, concurrency-safe **LRU cache** for Go programs.

## The problem
An unbounded cache eventually saturates memory. Writing correct, thread-safe eviction is trickier than it looks.

## What it actually does
Provides a generic LRU cache protected by a lock.
Offers 2Q, ARC and time-to-live (`expirable`) variants.
`simplelru` offers the version without synchronization.
Based on Groupcache's cache.

## How it is wired
```mermaid
flowchart TD
  LRU["lru.go"] --> SIMPLE["simplelru/lru.go"]
  Q2["2q.go"] --> SIMPLE
  ARC["arc/arc.go"] --> SIMPLE
  SIMPLE --> IFACE["lru_interface.go"]
  SIMPLE --> LIST["internal/list.go"]
  EXP["expirable_lru.go"] --> LIST
```

## Trying it
No documented command. The README gives an example with `lru.New[int, any](128)` after importing `github.com/hashicorp/golang-lru/v2`.

## Cost and gotchas
Free, under MPL-2.0: modified files must stay under this license. The cache lives in the process memory.

## What it is not
It is not a distributed or persistent cache. It shares nothing between several instances of a service.

## Alternatives
No alternative named in the README, Groupcache being only the source of inspiration.

## For you
Ignore outside Go development: in Python, caching goes through other tools, and the component has nothing specific to data.
