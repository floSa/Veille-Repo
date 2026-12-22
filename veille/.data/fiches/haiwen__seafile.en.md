# haiwen/seafile

> Self-hosted **file storage and synchronization**, for teams concerned about their data.

## The problem
Cloud sharing services hand the files to a third party.

## What it actually does
Libraries sync separately, by deltas, with resume and versions.
Password encryption, sharing by links and a virtual drive.
Metadata, wiki and collaborative editor are also announced. This repository is the client sync daemon.

## How it is wired
```mermaid
flowchart TD
  WT["wt-monitor.c"] --> SM["sync-mgr.c"]
  SD["seaf-daemon.c"] --> SM
  SM --> HT["http-tx-mgr.c"]
  SD --> RM["repo-mgr.c"]
  RM --> CM["commit-mgr.c"]
  CM --> BM["block-mgr.c"]
  BM --> CR["seafile-crypt.c"]
```

## Trying it
No command in the README; it points to the build manual.

## Cost and gotchas
The server lives in other repositories under AGPLv3; the client is announced as GPLv2. A Pro offering exists.

## What it is not
This repository alone does not make a server.
Not a versioning tool for datasets or models.

## Alternatives
No alternative named in the README.

## For you
Watch: a credible team solution for sharing files, provided you take on operating it.
