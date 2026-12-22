# RocketChat/Rocket.Chat

> **A self-hostable team messaging platform, for organisations that care about their data.**

## The problem
Hosted messaging services put your exchanges with a third party.
Isolated or regulated environments cannot use them.

## What it actually does
Real-time messages, voice calls, federation, identity management and end-to-end encryption.
Apps are added through a marketplace and the Apps-Engine.
The client loads messages, subscribes to updates and keeps a cache.

## How it is wired
```mermaid
flowchart TD
  U["Utilisateur"] --> CL["orchestrator.ts"]
  CL --> ROOM["MessageContentBody.tsx"]
  ROOM --> SYNC["Message Query Sync"]
  SYNC --> RT["Realtime Streams"]
  SYNC --> QC["queryClient.ts"]
  APPS["bridges.js"] --> EV["outgoingEvents.ts"]
```

## Trying it
No server command in the README (see the Docker, Podman or Kubernetes deployment guide).
```bash
sudo snap install rocketchat-desktop
```

## Cost and gotchas
Check the system requirements before deploying. A premium cloud offering exists, and the licence is not identified by GitHub.

## What it is not
Not a simple maintenance-free container: a platform to operate.
Not all features are necessarily free, not specified here.

## Alternatives
None named in the README.

## For you
Keep an eye on it: relevant if your organisation wants to plug agents into a sovereign internal messaging system, otherwise too broad.
