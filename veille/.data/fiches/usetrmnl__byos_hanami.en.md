# usetrmnl/byos_hanami

> **Self-hosted server for TRMNL screens, identical to the Terminus repository.**

## The problem
Driving your TRMNL screens through the hosted service leaves the data with the vendor.

## What it actually does
Manages devices, screens, playlists, extensions and firmware.
Written in Ruby with Hanami, PostgreSQL, Valkey and Sidekiq.
The README is that of `usetrmnl/terminus`, which its links point to.

## How it is wired
```mermaid
flowchart TD
  CR["config.ru"] --> ACT["app/actions"]
  ACT --> CT["app/contracts"]
  ACT --> VW["app/views"]
  ACT --> AS["app/aspects"]
  CR --> SA["slices/authentication"]
  CFG["config/providers"] --> DB["config/db"]
```

## Trying it
```bash
curl https://raw.githubusercontent.com/usetrmnl/terminus/refs/heads/main/scripts/docker/quick.sh | bash
```

## Cost and gotchas
Free. The quick script cannot be run twice and is for trial only. The first person to register gets all rights.

## What it is not
It is not a stable version: beta before 1.0. There is nothing to display without a device, real or virtual.

## Alternatives
- usetrmnl/terminus: the name under which the README presents this server.
- pradeepbbl/terminus-kubernetes: deployment on Kubernetes.

## For you
Skip, and look at Terminus instead if the subject interests you, since this repository is a duplicate.
