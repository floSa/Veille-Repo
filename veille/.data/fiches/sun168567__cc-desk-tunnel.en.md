# sun168567/cc-desk-tunnel

> Runs Claude Code on your server and uses it as the executor on all your machines through a tunnel.

## The problem
Claude Code installed on every computer scatters sessions, memory and credentials, and internal machines without a public IP are hard to reach.

## What it actually does
A Docker server keeps sessions, context and the Claude account. Each computer opens an outgoing WSS tunnel; Claude reads files and runs commands there over SSH. Graphical and terminal (`ccdt`) clients, optional browser and mobile access. A layer on top of the official Claude Code.

## How it is wired
Simplified diagram based on the card, no diagram provided.
```mermaid
flowchart LR
  A[Client graphique / ccdt] --> B[apps/server Docker]
  B --> C[Claude Code officiel]
  A -->|WSS sortant| B
  B -->|SSH dans le tunnel| D[Ordinateurs connectés]
  E[packages/protocol] --- A
  E --- B
```

## Trying it
```bash
sudo bash -c "$(curl -fsSL https://github.com/sun168567/cc-desk-tunnel/releases/latest/download/install.sh)"
sudo cc-desk-tunnel status
sudo cc-desk-tunnel logs
```

## Cost and gotchas
Linux server with Docker and an open TCP port (8787). Claude subscription or pay-per-use API key; the README reports roughly double consumption of the 5-hour quota through the Agent SDK. The server can run commands on all linked machines.

## What it is not
Not a sandbox nor a guarantee for your Claude account: the README says so. Code mostly written by AI, with no security audit. Single-user use. Documentation mostly in Chinese.

## Alternatives
- Claude Code locally: simpler and lower latency with a single machine, according to the README.

## For you
Watch: the architecture of a central agent with machines as "hands" is instructive, but the security risk (generalized remote execution, single maintainer) rules out serious use.
