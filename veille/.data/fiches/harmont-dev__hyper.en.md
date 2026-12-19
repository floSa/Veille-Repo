# harmont-dev/hyper

> Distributed Firecracker microVM orchestrator in Elixir, with copy-on-write disks.

## The problem
Cloud sandboxes for agents are expensive, limited or unreliable, and few offer fast open-source disk forking.

## What it actually does
Starts Firecracker microVMs from OCI images, with a copy-on-write filesystem. Nodes join the cluster and become executors. Scheduling favors the nodes that share the most resources. It exposes an Elixir API and a gRPC API.

## How it is wired
```mermaid
flowchart TD
    A["Application Elixir ou gRPC"] --> B["Hyper : orchestrateur"]
    B --> C["Nœud 1 : Firecracker"]
    B --> D["Nœud 2 : Firecracker"]
    B --> E["PostgreSQL"]
    C --> F["Disque COW superposé"]
```
Simplified diagram based on the sheet, no diagram supplied.

## Trying it
```sh
git clone https://github.com/harmont-dev/hyper && cd hyper
./setup.sh
iex -S mix
```

## Cost and gotchas
Requires Ubuntu or Debian with KVM (bare metal or nested virtualization), Elixir and a Postgres database. The gRPC API is unauthenticated and disabled by default. Status is "early", with no support or SLA.

## What it is not
No snapshot of RAM (not planned). Not a managed service: you operate it yourself. Product designed mainly for harmont.dev.

## Alternatives
Daytona: better support. Freestyle.sh: faster, especially for RAM forking. Runloop: mentioned but judged limited by the author.

## For you
Watch: useful if you run agents in self-hosted sandboxes, but the project is young and without support.
