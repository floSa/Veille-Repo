# libp2p/rust-libp2p

> **Modular peer-to-peer networking stack** in Rust, implementing the libp2p specification.

## The problem
Building a peer-to-peer network means handling transports, encryption, multiplexing, discovery and broadcast.

## What it actually does
`core` defines the transport and multiplexing interfaces, crates implement them, `swarm` orchestrates connections and protocols such as gossipsub, kad or relay plug into it. Used by Substrate and Lighthouse, among others.

## How it is wired
```mermaid
flowchart TD
  id["identity/"] --> core["core/"]
  trans["transports/"] --> core
  mux["muxers/yamux"] --> core
  core --> swarm["swarm/"]
  swarm --> gos["protocols/gossipsub"]
  swarm --> kad["protocols/kad"]
  gos --> facade["libp2p/"]
```

## Trying it
No documented command; examples are in the examples folder, documentation on docs.rs.

## Cost and gotchas
Free. Rust required; assembling the blocks requires understanding the `NetworkBehaviour` model.

## What it is not
Not a ready-to-use network or a service: a library. Vulnerabilities are reported privately.

## Alternatives
None named as a substitute in the README.

## For you
Skip it unless you are building a distributed system without a central server; rare in classic data and MLOps.
