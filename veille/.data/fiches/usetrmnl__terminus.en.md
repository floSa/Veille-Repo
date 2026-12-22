# usetrmnl/terminus

> **Self-hosted server for managing TRMNL screens on your own network.**

## The problem
The hosted TRMNL service does not suit those who want to keep network and data at home.

## What it actually does
Provides a dashboard, devices, sensors, an API, screens, playlists, extensions and accounts.
Supports virtual devices.
Remains compatible with the Core server, with features of its own.

## How it is wired
```mermaid
flowchart TD
  DK["Dockerfile et compose.yml"] --> CR["config.ru"]
  CR --> ACT["app/actions"]
  ACT --> CT["app/contracts"]
  ACT --> VW["app/views"]
  ACT --> AS["app/aspects"]
  CR --> SA["slices/authentication"]
```

## Trying it
```bash
git clone https://github.com/usetrmnl/terminus
cd terminus
bin/setup
```

## Cost and gotchas
Free software; the TRMNL screen is bought separately. Outside Docker, you need Ruby, Node, PostgreSQL and Valkey. Firmware 1.6.10 or later requires Terminus 0.42.0 or later.

## What it is not
It is not a stable product: beta before 1.0, changes to deal with are possible.

## Alternatives
- pradeepbbl/terminus-kubernetes: Kubernetes deployment variant.

## For you
Skip, since it is a display gadget, unless you want a metrics monitoring screen at home.
