# marcpope/borgbackupserver

> **Self-hosted web interface for driving BorgBackup backups across several machines.**

## The problem
Managing BorgBackup by hand on several machines makes schedules and failures hard to track.

## What it actually does
An agent polls the server over HTTPS and backs up over SSH in append-only mode. File-by-file restore thanks to a ClickHouse catalogue, MySQL and PostgreSQL pre-dumps, S3 copy, alerts and Prometheus metrics.

## How it is wired
```mermaid
flowchart TD
  AG["bbs-agent.py"] --> API["AgentApiController.php"]
  API --> QM["QueueManager.php"]
  SC["scheduler.php"] --> SS["SchedulerService.php"]
  SS --> QM
  QM --> BC["BorgCommandBuilder.php"]
  CI["CatalogImporter.php"] --> CH["Core/ClickHouse.php"]
```

## Trying it
No installation command in the README: two guides on the Wiki (Ubuntu server or Docker).

## Cost and gotchas
Plan for a server, storage, MySQL 8 and ClickHouse; S3 billed separately. Recent project (early 2026) for critical data: test restoring. License not identified.

## What it is not
It is not a backup engine: it orchestrates BorgBackup. Agents cannot delete archives; pruning is done server side.

## Alternatives
None cited in the README.

## For you
Keep an eye on it if you manage workstations or compute servers to back up; the Prometheus metrics are well thought out.
