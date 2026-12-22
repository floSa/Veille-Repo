# bbc/tams

> **API specification** for a store of time-addressed immutable media, for broadcasting.

## The problem
Media held as files or streams force you to copy data for each edit.

## What it actually does
Defines immutable flows in OpenAPI, located by identifier and time range.
Separates metadata (for example DynamoDB) and media objects (for example S3).
Allows clips to be recomposed by reference; Python scripts show ingestion and playback.

## How it is wired
```mermaid
flowchart TD
  SC["api/schemas/flow-segment.json"] --> YA["TimeAddressableMediaStore.yaml"]
  AD["docs/adr/0007"] --> YA
  IH["examples/ingest_hls.py"] --> CL["examples/utils/client.py"]
  OF["examples/outgest_file.py"] --> CL
  CL --> YA
  AZ["authz_proxy/api.py"] --> YA
```

## Trying it
```bash
make lint
make render
make mock-server-up
```

## Cost and gotchas
Free specification, Apache-2.0. The targets require Docker, with some images x86-64 only. A real server will cost in cloud storage.

## What it is not
It is not a usable server: only the API and a mock.
Authorization is left to the implementer.

## Alternatives
No alternative named in the README.

## For you
Watch if you handle video at scale: splitting metadata from objects and copy-on-write are useful models.
