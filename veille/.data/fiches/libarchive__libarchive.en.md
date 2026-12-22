# libarchive/libarchive

> **C library for streaming archive reading and writing**, with tar and cpio tools.

## The problem
Handling each archive and compression format separately multiplies code and dependencies.

## What it actually does
One API for all formats, with automatic detection on reading.
Processes in a single pass archives larger than the disk.
Provides `bsdtar`, `bsdcpio`, `bsdcat` and `bsdunzip`.

## How it is wired
```mermaid
flowchart TD
  T["bsdtar"] --> C["libarchive Core API"]
  CP["bsdcpio"] --> C
  C --> E["archive_entry.c"]
  C --> V["archive_virtual.c"]
  C --> F["Format Modules"]
  C --> FL["Filter Modules"]
```

## Trying it
No documented command; the build is described in INSTALL (`cmake` or `configure`).

## Cost and gotchas
No random access or in-place modification. The library locks nothing, and `archive_write_disk_header()` is not thread-safe on POSIX.

## What it is not
Not a Python package. Don't use it to modify an existing archive.

## Alternatives
None named in the README.

## For you
Worth knowing if you read large archived datasets as streams; otherwise the Python standard library is enough.
