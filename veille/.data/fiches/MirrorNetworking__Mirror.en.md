# MirrorNetworking/Mirror

> **Networking library** for multiplayer Unity games, server and client in a single project.

## The problem
Synchronizing players means handling transport, remote calls, shared state and latency, which takes a long time to write.

## What it actually does
Replaces `MonoBehaviour` with `NetworkBehaviour`, with `SyncVar`, commands and RPCs injected by IL post-processing. KCP transport by default, with TCP, WebSocket and Steam or Epic relays possible. Interest management, interpolation and latency simulation.

## How it is wired
Simplified diagram based on the sheet; the diagram provided shows no C# code.
```mermaid
flowchart TD
  P["NetworkBehaviour"] --> S["NetworkServer"]
  P --> C["NetworkClient"]
  S --> T["Transport KCP"]
  C --> T
  I["Interest Management"] --> S
```

## Trying it
No documented command: download Mirror, open an example in Unity and run it.

## Cost and gotchas
Free, under MIT. The real requirement is Unity (2019 to 2022 LTS or 6000.1) and C#. The Guard anti-cheat is obtained separately on the Asset Store. Encryption and lag compensation are in beta.

## What it is not
It is not hosting nor a matchmaking service. Prediction is still being researched. The audience figures come from the project.

## Alternatives
None named in the README.

## For you
Unity game networking: nothing to take from it for data or AI.
