# edgehog-device-manager/edgehog

> **IoT fleet management platform** (updates, containers, files) for embedded teams.

## The problem
Updating and monitoring embedded devices one by one does not scale.

## What it actually does
Tracks the fleet's state and telemetry, launches OTA update campaigns.
Deploys Docker containers remotely, geolocates and manages files.
Everything is exposed through a GraphQL API; communication goes through Astarte (MQTT).

## How it is wired
Simplified diagram based on the description, no diagram supplied.
```mermaid
flowchart TD
  UI["Frontend"] --> API["API GraphQL"]
  API --> EH["Edgehog en Elixir"]
  EH --> PG["PostgreSQL"]
  EH --> S3["Stockage S3"]
  EH --> AST["Astarte"]
  AST --> DEV["Appareils via MQTT"]
```

## Trying it
```bash
git clone --recurse-submodules git@github.com:edgehog-device-manager/edgehog.git
cd edgehog
just provision-tenant
```

## Cost and gotchas
Requires an Astarte instance, PostgreSQL 13+, S3 storage and Kubernetes in production.
Local development requires Elixir, Erlang and the `just` command.

## What it is not
Not a standalone system: without Astarte, nothing communicates with the devices.
Nor a model deployment tool in itself.

## Alternatives
Not documented.

## For you
Worth watching if you deploy models on edge devices: container management and OTA are directly useful there.
