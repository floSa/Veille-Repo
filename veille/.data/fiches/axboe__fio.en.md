# axboe/fio

> **Flexible I/O tester** that simulates a disk workload described in a file.

## The problem
Measuring a disk under a precise workload otherwise means writing a custom test program every time.

## What it actually does
Spawns threads or processes that perform the requested type of I/O, according to a job file or command-line options. Several engines (including libaio, HTTP), client-server mode, statistics and plotting tools. Runs on Linux, BSD, Windows, macOS and others.

## How it is wired
```mermaid
flowchart TD
  EXA["examples/*.fio"] --> BAK["backend.c"]
  CLI["client.c"] --> BAK
  BAK --> ENG["engines/"]
  ENG --> OSD["os/ et oslib/"]
  BAK --> ETA["eta.c statistiques"]
  ETA --> TOO["tools/"]
```

## Trying it
```bash
./configure
make
make install
fio [options] [jobfile] ...
```

## Cost and gotchas
Free, also packaged in most distributions. GNU make required. `libaio-dev` needed for that engine. Root only if the targeted files or devices require it.

## What it is not
It is not a disk health check. Writing directly to a device destroys its data. The official channel is git.kernel.org, GitHub is a mirror.

## Alternatives
None named in the README.

## For you
Useful for checking that storage keeps up with loading a training dataset before blaming the GPU.
