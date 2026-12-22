# wine-mirror/wine

> **Runs Windows programs** on Linux, FreeBSD, macOS and other Unix systems.

## The problem
Some software only exists for Windows.

## What it actually does
A loader runs DOS, Windows 3.x, Win32 and Win64 binaries.
Winelib reimplements the Windows APIs with Unix, X11 or Mac equivalents.
Winelib also lets you port Windows code natively.

## How it is wired
```mermaid
flowchart TD
  CFG["configure"] --> LDR["loader/main.c"]
  LDR --> NT["dlls/ntdll"]
  NT --> SRV["server/"]
  DLL["dlls/"] --> NT
  PRG["programs/"] --> DLL
  WIDL["tools/widl"] --> INC["include/"]
```

## Trying it
```bash
./configure
make
make install
./wine notepad
```

## Cost and gotchas
Compiling needs X11 headers, flex and bison; 32-bit libraries to install on a 64-bit system.
LGPL according to the README. This repository is a mirror, development happens on gitlab.winehq.org.

## What it is not
Not a virtual machine nor a compatibility guarantee: programs may crash.

## Alternatives
No alternative named in the README.

## For you
Keep an eye on it: a useful workaround if a business tool only exists on Windows; prefer your distribution's package to compiling.
