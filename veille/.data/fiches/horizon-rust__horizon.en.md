# horizon-rust/horizon

> **Rewrite of Minecraft in Rust**, client and server, for players who own the game.

## The problem
The Java game can be resource-hungry and slow to start, on both client and server.

## What it actually does
Client and server announced as compatible with Java Edition 26.3 worlds and servers.
It builds its files from the purchased game.
A system of mods executed in WebAssembly and shaders are planned.

## How it is wired
```mermaid
flowchart TD
  LS["launcher/src"] --> CL["horizon-client"]
  CL --> RE["horizon-client-render"]
  CL --> WO["horizon-world"]
  CL --> WA["horizon-mod-wasm"]
  MH["mods/horizon"] --> WA
  RE --> TP["wgpu-hal"]
```

## Trying it
No documented command: download from playhorizon.dev or the releases.

## Cost and gotchas
A copy of Minecraft: Java Edition is mandatory. A very recent project with many open tickets.
The README cites LGPL v3 while the catalog does not identify it.

## What it is not
Not an official Mojang or Microsoft product.
The displayed performance gains come from the project itself.

## Alternatives
No alternative named in the README apart from the Java mods cited for comparison.

## For you
Ignore: it is a game; only the Rust and WebAssembly engineering exercise has curiosity value.
