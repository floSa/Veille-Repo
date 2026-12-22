# maharmstone/btrfs

> **A Windows driver that reads and writes the Linux Btrfs file system.**

## The problem
Windows cannot mount a Btrfs volume, which is a nuisance when dual booting.

## What it actually does
Reimplements Btrfs from scratch: reading, writing, RAID, compression, snapshots, sending and receiving subvolumes.
Adds an Explorer extension and `mkbtrfs.exe` for formatting.
Maps Linux users to Windows users through the registry.

## How it is wired
```mermaid
flowchart TD
  shell["shellext/main.cpp"] --> btrfs["btrfs.c"]
  mk["mkbtrfs.c"] --> btrfs
  btrfs --> read["read.c"]
  btrfs --> write["write.c"]
  read --> tree["treefuncs.c"]
  write --> tree
  tree --> ext["extent-tree.c"]
```

## Trying it
```bash
choco install winbtrfs
scoop bucket add nonportable
scoop install winbtrfs-np -g
```

## Cost and gotchas
Free under the LGPL. Secure Boot may block loading and require a registry change.
The author disclaims all liability: keep backups.

## What it is not
Not the Linux kernel code, and no quota management or defragmentation for now.
The volume does not appear in Disk Management.

## Alternatives
No alternative named in the README.

## For you
Skip it unless you dual boot with data on Btrfs: a third-party kernel driver is only justified in that case.
