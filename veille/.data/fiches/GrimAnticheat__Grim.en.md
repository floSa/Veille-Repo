# GrimAnticheat/Grim

> Server-side **Minecraft anticheat** that simulates players' possible movements, for server administrators.

## The problem
Movement and interaction cheats ruin a public server.
Rough thresholds produce false positives with latency and mixed versions.

## What it actually does
The engine replays the movements allowed for each client version, from 1.8 to 26.3.
It maintains a per-player replica of the world from the packets, compensates for latency and inventory, and runs on the Netty threads.
Geyser players are exempt.

## How it is wired
```mermaid
flowchart TD
  LV["libs.versions.toml"] --> COM["common : checks et simulation"]
  COM --> BUK["bukkit : Spigot Paper Folia"]
  COM --> FSH["fabric/shared"]
  FSH --> FINT["fabric/intermediary"]
  FSH --> FOFF["fabric/official"]
```

## Trying it
```bash
git clone https://github.com/GrimAnticheat/Grim.git
cd Grim
./gradlew build
```

## Cost and gotchas
Requires Java 17 and a Spigot, Paper, Folia or Fabric server.
Behind a proxy, ViaVersion and Floodgate go on the game server, not on the proxy.

## What it is not
The open source 2.0 branch is considered complete: further changes depend on contributions or sponsorship.
Additional (heuristic) checks are announced in a paid premium version.

## Alternatives
Not documented: the README names no competitor.

## For you
Skip for a data profile, since it is a game plugin; only the deterministic simulation with latency compensation deserves a look.
