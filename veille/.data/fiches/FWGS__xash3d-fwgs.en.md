# FWGS/xash3d-fwgs

> **Cross-platform game engine** compatible with Half-Life, for players and mod makers.

## The problem
The original Half-Life engine does not run on every platform or architecture.

## What it actually does
Runs Half-Life data on Windows, Linux, BSD, Android and iOS, x86 or ARM.
OpenGL, GLES or software renderers, dedicated server, voice, IPv6.
GoldSrc-compatible virtual file system.
A heavily modified fork of Unkle Mike's Xash3D.

## How it is wired
Simplified diagram based on the code diagram.
```mermaid
flowchart TD
  APP["android/"] --> ENG["engine/"]
  ENG --> VFS["filesystem/"]
  ENG --> REF["ref/gl et ref/soft"]
  ENG --> PLAT["engine/platform/"]
  SRV["engine/server/"] --> VFS
  WAF["wscript"] --> ENG
```

## Trying it
```bash
git clone --recursive https://github.com/FWGS/xash3d-fwgs
./waf configure
./waf build
```

## Cost and gotchas
You need the `valve` folder from a purchased copy of Half-Life. No licence detected by GitHub.
On 64-bit, games must be recompiled; third-party builds may contain malware.

## What it is not
Not a game: no assets supplied.
Do not use GitHub's ZIP archives, which lack the dependencies.

## Alternatives
No alternative named in the README.

## For you
Skip: retro game engine, nothing for a data profile.
