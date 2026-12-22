# jimsalterjrs/sanoid

> Policy-based ZFS snapshot management and replication between machines, for administrators.

## The problem
Creating, purging and replicating ZFS snapshots by hand eventually gets forgotten. The backup is then missing when it matters.

## What it actually does
`sanoid` reads a TOML file, takes snapshots and purges old ones according to retention templates. It monitors snapshots, health and pool capacity for Nagios. `syncoid` replicates incrementally, locally or over SSH, with resume. Scripts can run before and after.

## How it is wired
```mermaid
flowchart TD
  C1["sanoid.conf"] --> S1["sanoid"]
  C2["sanoid.defaults.conf"] --> S1
  S1 --> S2["syncoid"]
  P["packages/debian"] --> S1
  T["tests/run-tests.sh"] --> S2
```

## Trying it
```bash
syncoid data/images/vm backup/images/vm
syncoid data/images/vm root@remotehost:backup/images/vm
```
The documented cron job runs `/usr/local/bin/sanoid --cron`.

## Cost and gotchas
Free, but ZFS is mandatory. Options such as `--force-delete` destroy datasets on the target.

## What it is not
It is not a backup tool for other file systems. Replicated snapshots are not atomic across datasets.

## Alternatives
None named in the README.

## For you
Worth watching: relevant if your training data lives on a ZFS server, useless on cloud object storage.
