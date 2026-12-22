# reactos/reactos

> **Free operating system** compatible with Windows NT applications and drivers.

## The problem
Old Windows software and drivers have no free alternative apart from Wine under Linux.

## What it actually does
Reimplements the kernel, window management, drivers, networking and the Win32 API, with the user-space part relying largely on Wine. Mainly targets Windows Server 2003, with an eye on Vista and beyond.

## How it is wired
```mermaid
flowchart TD
  A["Applications Windows"] --> API["winuser.h Win32"]
  API --> WS["win32ss"]
  WS --> K["ntoskrnl"]
  K --> D["drivers"]
  N["tcpip"] --> K
  S["services"] --> K
```

## Trying it
```bash
configure.sh
ninja bootcd
```
Daily images are also available.

## Cost and gotchas
Free, GPL-2.0. Build with RosBE or MSVC 2019+, install on a FAT16 or FAT32 partition (BtrFS experimental).

## What it is not
Alpha quality: it may corrupt data on disk, test it in a virtual machine. It is not a layer on top of Linux.

## Alternatives
- Wine: runs Windows applications on another system, without replacing it.

## For you
Skip, since an alpha system is of no use for any data or AI workload.
