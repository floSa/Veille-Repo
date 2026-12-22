# marcussacana/DirectPackageInstaller

> An application that previews and sends PKG packages to a modded PS4 or PS5.

## The problem
Installing a package on a console means downloading it and then transferring it, slowly.

## What it actually does
Sends a PKG by direct link through Remote Package Installer, GoldHEN or etaHEN.
Acts as a proxy, downloads in segments and handles RAR or 7z archives and NFS sources.
An experimental CLI exists.

## How it is wired
```mermaid
flowchart TD
  DESK["Desktop"] --> CORE["DirectPackageInstaller"]
  AND["Android"] --> CORE
  WEB["Web"] --> CORE
  CORE --> PAY["Payload/main.c"]
  PAY --> LIBJ["ps4-libjbc"]
  BUILD["Build.cmd"] --> CORE
```

## Trying it
```bash
./DirectPackageInstaller.Desktop -help
dotnet DirectPackageInstaller.Desktop.dll
```

## Cost and gotchas
.NET 8 runtime required outside macOS, an already modded console, disk space equal to the PKG. Piracy is your own responsibility.

## What it is not
It is not a console unlocking tool. The CLI handles neither archives nor segmented mode.

## Alternatives
No alternative named in the README.

## For you
Skip it: a utility for modded consoles, unrelated to data or AI.
