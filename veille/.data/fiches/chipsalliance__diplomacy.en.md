# chipsalliance/diplomacy

> **Parameter negotiation framework** for Chisel, aimed at circuit designers.

## The problem
Interconnect parameters between hardware blocks must agree before generation.
Propagating them by hand is error-prone.

## What it actually does
It is organized around LazyModule and a graph of nodes.
Source, sink, nexus and adapter nodes exchange parameters before the hardware is instantiated.
Everything is compiled with Mill and packaged with Nix.

## How it is wired
```mermaid
flowchart TD
  FLAKE["flake.nix"] --> PKG["nix/pkgs/diplomacy.nix"]
  PKG --> MILL["build.sc et common.sc"]
  MILL --> LM["lazymodule"]
  LM --> NODES["nodes BaseNode"]
  NODES --> VAR["SourceNode SinkNode"]
  NODES --> BB["bundlebridge"]
```

## Trying it
```bash
nix develop .#diplomacy -c mill mill.bsp.BSP/install
```

## Cost and gotchas
Nix with flakes. Documentation is announced but almost nonexistent, and the last push is more than a year old (December 2025).

## What it is not
It is not a complete chip generator.
It is not a project documented for beginners.

## Alternatives
No alternative named in the README.

## For you
Skip it: a Chisel hardware design tool, unrelated to data or MLOps work.
