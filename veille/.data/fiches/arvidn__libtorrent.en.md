# arvidn/libtorrent

> **C++ library** for the BitTorrent protocol and its extensions, for servers and embedded devices.

## The problem
Implementing BitTorrent and its extensions correctly is long and riddled with edge cases.
You need a configurable engine, from server to embedded.

## What it actually does
Implements the protocol and the most common extensions, including the Kademlia DHT with ed25519 signatures.
Exposes a C++ API, with Python and C bindings.
Covered by tests, fuzzers and a simulation folder.

## How it is wired
```mermaid
flowchart TD
  PY["bindings/python"] --> INC["include/libtorrent"]
  EX["examples"] --> INC
  INC --> SRC["src"]
  SRC --> KAD["src/kademlia"]
  SRC --> ED["src/ed25519"]
  TST["test"] --> SRC
```

## Trying it
```bash
b2
```
To be run at the root, with boost and boost-build installed; the examples build from their own folder.

## Cost and gotchas
Free; depends on Boost.
License not identified by GitHub: read it before embedding the library.

## What it is not
Not a ready-to-use torrent client with an interface.
The README stays brief and points to libtorrent.org for documentation.

## Alternatives
Not documented in the README.

## For you
Skip unless you need to distribute large datasets peer to peer, where the Python bindings would be the entry point.
