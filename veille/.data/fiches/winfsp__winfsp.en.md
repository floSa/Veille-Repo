# winfsp/winfsp

> **A platform for writing Windows user-space file systems, FUSE-style.**

## The problem
Exposing storage as a Windows drive requires writing a kernel driver.
That is difficult, and a mistake crashes the machine.

## What it actually does
A kernel driver receives the requests and a DLL forwards them to your callbacks.
Native API, FUSE2, FUSE3 and .NET.
Provides MEMFS as an example, a service launcher and Explorer integration; Windows 7 to 11, x86, x64, ARM64.

## How it is wired
```mermaid
flowchart TD
  DRV["src/sys/driver.c"] --> IOQ["src/sys/ioq.c"]
  IOQ --> FS["src/dll/fs.c"]
  FS --> OP["src/dll/fsop.c"]
  FUSE["src/dll/fuse/fuse.c"] --> FS
  NET["FileSystemHost.cs"] --> LIB["src/dll/library.c"]
  MEM["tst/memfs/memfs.cpp"] --> LIB
```

## Trying it
```bash
net use X: \\memfs64\test
net use X: /delete
```

## Cost and gotchas
GPLv3 with an exception for free software; a proprietary product must take the commercial license.
Install the "Developer" option to get the headers and MEMFS.

## What it is not
Not a ready-to-use cloud or network file system.
Nothing for Linux or macOS.

## Alternatives
None cited in the README; FUSE serves as the comparison point on Linux.

## For you
Keep in mind if you need to mount a data store as a drive on Windows; otherwise off topic.
