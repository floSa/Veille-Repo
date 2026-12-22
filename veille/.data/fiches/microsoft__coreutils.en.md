# microsoft/coreutils

> Native **Unix utilities** for Windows, gathered by Microsoft into a single binary.

## The problem
Linux scripts and habits do not carry over as is under CMD or PowerShell.

## What it actually does
Packages uutils/coreutils, findutils and grep into a multi-call binary.
Same commands and options as on Linux, with documented differences.
`coreutils-manager` lets you disable commands.

## How it is wired
```mermaid
flowchart TD
  main["src/main.rs"] --> mgr["src/manager.rs"]
  main --> find["deps/ntfind"]
  main --> sort["deps/ntsort/sort.c"]
  ps["build.ps1"] --> main
  iss["coreutils.iss"] --> pw["src/pwsh-install.ps1"]
```

## Trying it
```bash
winget install Microsoft.Coreutils
```

## Cost and gotchas
PowerShell 7.4 minimum. Some names conflict with built-in commands; CRLF line endings can be surprising.

## What it is not
It is not WSL: no POSIX signals, no `/dev/null`, no `chmod` or `kill`.
The project is announced as a preview.

## Alternatives
uutils/coreutils: the upstream project, packaged here.

## For you
Worth watching if your data scripts must run on Windows without WSL; otherwise WSL remains more complete.
