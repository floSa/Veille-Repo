# ViaVersion/ViaVersion

> **Minecraft plugin** allowing recent clients to join older servers.

## The problem
Each new version of the Minecraft client cuts off access to servers that stayed on an earlier version.

## What it actually does
It translates the protocol between a recent client and an older server.
The base jar runs on Paper and Velocity; sister projects cover Fabric, Forge, Bungee, Sponge or a standalone proxy.
The public API, under MIT, is separate from the protocols under GPL.

## How it is wired
```mermaid
flowchart TD
  API["api/src"] --> COM["common/src"]
  BL["build-logic"] --> COM
  COM --> BUK["bukkit/src"]
  COM --> LEG["bukkit-legacy/src"]
  COM --> VEL["velocity/src"]
  BUK --> UNI["universal jar final"]
  VEL --> UNI
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free; you need a compatible Java server. Accuracy is better on Paper and through ViaFabricPlus client-side than on the other platforms.

## What it is not
Not the reverse direction: an old client on a recent server is the job of other Via projects. Nor is it a Minecraft server.

## Alternatives
The other Via* projects are mentioned without a specific repository name.

## For you
Only useful for administering a Minecraft server; no value for data or MLOps.
