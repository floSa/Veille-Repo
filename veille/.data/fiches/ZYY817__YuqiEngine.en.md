# ZYY817/YuqiEngine

> **Windows tool** for system optimisation, diagnostics and restoration, with documentation in Chinese.

## The problem
Optimisation settings are scattered across Windows and hard to revert.
Changes are often applied without checking the actual state.

## What it actually does
It reads the system state, explains each setting, applies the chosen ones and offers restoration.
The public code is a reconstructed and incomplete version: the full source was lost in August 2026.
The published binaries correspond to earlier versions.

## How it is wired
```mermaid
flowchart TD
  SH["GameOptimizer.Shell"] --> CO["GameOptimizer.Core"]
  SH --> IN["Infrastructure.Windows"]
  CO --> CT["ModuleContracts"]
  IN --> CT
  T["GameOptimizer.Tests"] --> CO
  T --> SH
```

## Trying it
```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath '.\下载的文件名.exe'
```

## Cost and gotchas
Modifies registry and services, sometimes as administrator; unsigned binary.
Make a backup and a restore point. Commercial use is forbidden by the README.

## What it is not
It is not a guaranteed performance gain.
The published code is not that of the binaries, and maintenance is not assured.

## Alternatives
No alternative named in the README.

## For you
Skip it: high system risk, incomplete code and no data value.
