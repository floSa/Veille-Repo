# M2Team/NanaZip

> **Modern Windows archiver** derived from 7-Zip, with Explorer integration.

## The problem
7-Zip integrates poorly with recent Windows and covers fewer formats and protections.

## What it actually does
It takes the 7-Zip engine and adds codecs (Zstandard, Brotli, LZ4) and many hashes.
It also reads disk images and formats such as SafeTensors and GGUF.
Distributed as MSIX, with a context menu and security hardening.

## How it is wired
```mermaid
flowchart TD
  APP["NanaZip.Modern/App.cpp"] --> CORE["NanaZip.Core"]
  CL["NanaZip.UI.Classic"] --> CORE
  COD["NanaZip.Codecs"] --> CT["IArchive.h"]
  CT --> CORE
  K7["K7Base"] --> APP
  APP --> PKG["MSIX package"]
```

## Trying it
No documented command: install from the Microsoft Store or the MSIX package in the releases.

## Cost and gotchas
Free, with a paid sponsor edition. Windows 10 2004 minimum, x64 or ARM64.
The portable version loses the context menu.

## What it is not
Not a cross-platform tool nor a compression library.
The "Classic" variant is still in progress.

## Alternatives
- mcmilk/7-Zip-zstd: if you want to stay on a classic 7-Zip with extra codecs.
- myfreeer/7z-build-nsis: for analysing NSIS scripts.

## For you
Worth watching: handy on Windows for inspecting SafeTensors or GGUF files, without being a central work tool.
