# kristapsdz/openrsync

> **Reimplementation of rsync** under the ISC license, designed first for OpenBSD.

## The problem
rsync is under the GPL, which hampers systems that want an equivalent under a permissive license.

## What it actually does
Synchronizes files by sending only the differing blocks: fast checksum then MD4. Compatible with rsync protocol 27, but with only part of the options. On OpenBSD, `pledge` and `unveil` restrict what the process can do.

## How it is wired
```mermaid
flowchart TD
  MAIN["main.c"] --> CLI["client.c"]
  MAIN --> SRV["server.c"]
  SRV --> SEND["sender.c"]
  CLI --> RECV["receiver.c"]
  SEND --> FL["flist.c"]
  RECV --> FL
  SEND --> BLK["blocks.c"]
  BLK --> HASH["hash.c"]
```

## Trying it
```bash
./configure
make
make install
openrsync -rlpt host:path/to/source dest
```

## Cost and gotchas
Requires zlib, and often `bmake` on Linux. Outside OpenBSD, the protections are not equivalent, as the author says for Linux.

## What it is not
Not a complete replacement for rsync. The author warns that data received from the network is written to disk without safeguards on unprotected systems.

## Alternatives
None cited in the README apart from rsync itself, to prefer if you need all the options.

## For you
Worth watching: interesting for reading the rsync algorithm, but rsync remains the choice for your data transfers.
