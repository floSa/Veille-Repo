# muesli/duf

> **Disk space display** in readable tables, for the terminal, cross-platform.

## The problem
The output of `df` mixes real disks and pseudo file systems, and is hard to read.

## What it actually does
It groups file systems and colors them according to remaining space.
Filters by type, mount point and columns, sorting of your choice.
JSON output for scripts.

## How it is wired
```mermaid
flowchart TD
  MN["main.go"] --> FL["filesystems_linux.go"]
  MN --> ML["mounts_linux.go"]
  MD["mounts_darwin.go"] --> MN
  MN --> GR["groups.go"]
  GR --> TB["table.go"]
  TM["themes.go"] --> SY["style.go"]
  SY --> TB
```

## Trying it
```bash
apt install duf
duf
duf --json
```

## Cost and gotchas
Free. The `apt` version assumes Ubuntu 22.04 or Debian 12; compiling requires Go 1.23.

## What it is not
It does not say which files take up the space.
Not a monitoring tool.

## Alternatives
No alternative named in the README.

## For you
Adopt: a small comfort on training machines, where disks fill up with models and caches.
