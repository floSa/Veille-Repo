# RsyncProject/rsync

> **Local or remote file copy and synchronisation** that transfers only the differences.

## The problem
Recopying large directories in full wastes time and bandwidth.

## What it actually does
Delta algorithm: only the differences cross the link, without having both files in the same place.
Used like scp, with many more options, over ssh or rsh.
Daemon mode possible with authentication and access control.

## How it is wired
```mermaid
flowchart TD
  cs["clientserver.c"] --> auth["authenticate.c"]
  cs --> acc["access.c"]
  cs --> fl["flist.c"]
  fl --> gen["generator.c"]
  gen --> chk["checksum.c"]
  gen --> fio["fileio.c"]
```

## Trying it
```bash
rsync --help
./configure
make
make install
```

## Cost and gotchas
Free, under the GNU GPL according to the README. Rsync must be present on both sides, with ssh recommended.

## What it is not
It is neither a versioning tool nor a two-way synchronisation.
The public daemon does not have ssh's protection.

## Alternatives
None named in the README.

## For you
Adopt: for moving datasets and checkpoints between machines, it resumes without retransferring everything.
