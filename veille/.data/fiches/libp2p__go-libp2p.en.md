# libp2p/go-libp2p

> **Peer-to-peer networking stack in Go**, for developers of decentralized applications.

## The problem
Building a peer-to-peer system means handling transports, encryption, multiplexing and protocols yourself.

## What it actually does
Builds a configurable host from options.
Separates transports, security and protocols, so you use only what you need.
Common interfaces in `core`, examples provided and Grafana dashboards.
Used by Kubo, Lotus or Prysm.

## How it is wired
```mermaid
flowchart TD
  OPT["options.go"] --> LP["libp2p.go"]
  LP --> CFG["config"]
  CFG --> HOST["p2p host"]
  HOST --> NET["p2p net"]
  NET --> TR["p2p transport"]
  NET --> SEC["p2p security"]
  HOST --> CORE["core"]
```

## Trying it
```bash
import "github.com/libp2p/go-libp2p"
```
This is the only instruction in the README: a Go import line, not a shell command.

## Cost and gotchas
Free (MIT). Needs a Go project. AI-assisted contributions must be disclosed in the pull request.

## What it is not
It is not a network or a service already running: it is a box of building blocks.
The README provides no tutorial; it points to the examples folder.

## Alternatives
- js-libp2p: the same stack in JavaScript.
- rust-libp2p: the same stack in Rust.

## For you
Skip it: a networking block for decentralized systems, rarely useful in data or MLOps.
