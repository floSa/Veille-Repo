# The412Banner/winlator-contents

> **JSON catalogue** of downloadable components (Wine, Proton, DXVK, Box64) for Android Winlator clients.

## The problem
Clients of the Winlator family need to know which components exist and where to download them.
Without a central index, each one maintains its links by hand.

## What it actually does
`contents.json` lists the components with type, version and URL; `wrappers.json` lists the graphics wrappers with an MD5 checksum and a version number that serves as an update signal.
The binaries are not in the repository: they are published as release files, mostly on The412Banner/Nightlies.
The repository also hosts the releases of the DroidDeck application, whose code is private.

## How it is wired
```mermaid
flowchart TD
  BB["linuxfs/build-base.sh"] --> LJ["linuxfs.json"]
  BP["desktop/build-pkg.sh"] --> DJ["desktop.json"]
  PK["desktop/base-packages.txt"] --> BP
  CJ["contents.json"] --> WJ["wrappers.json"]
  MC["steamlite/agent-src/main.cpp"] --> LJ
```

## Trying it
No install command documented: a client application consumes the raw URL of `contents.json`.

## Cost and gotchas
Free. No licence declared; the binaries come from several third-party authors.
DroidDeck's Linux runtime weighs about 790 MB on first launch.

## What it is not
It is neither an emulator nor a Winlator client.
It is not the DroidDeck source code, nor a repository of binaries verified by the original publishers.

## Alternatives
- The412Banner/Nightlies: hosts the archives themselves, to check for manual download.

## For you
Skip: it is an index for Windows gaming on Android, unrelated to data, AI or MLOps.
