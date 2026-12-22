# MUnique/OpenMU

> **A server rewritten from scratch for the MMORPG MU Online, for enthusiasts.**

## The problem
Existing private servers often derive from decompiled code, which is hard to extend.

## What it actually does
Server in C# mainly targeting season 6 episode 3, English protocol.
Network packets feed the game logic, persisted separately.
A web admin panel drives the server.
Deployment variants: all-in-one, distributed, Kubernetes.

## How it is wired
```mermaid
flowchart TD
  NET["src/Network"] --> GS["src/GameServer"]
  GS --> GL["src/GameLogic"]
  GL --> P["src/Persistence"]
  W["src/Web"] --> GL
  D["deploy/all-in-one"] --> GS
  T["tests/MUnique.OpenMU.Tests"] --> GL
```

## Trying it
```bash
cd docs-website
npm install
npm start
```
These commands only start the documentation; the server goes through the Docker image munique/openmu.

## Cost and gotchas
No version published to date. You need a compatible game client, not provided.

## What it is not
It is neither a complete game nor the official MU Online server.
The project is under development.

## Alternatives
None named in the README.

## For you
Skip: a game server in C#, useful only as an architecture example, unrelated to your topics.
