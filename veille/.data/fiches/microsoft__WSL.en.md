# microsoft/WSL

> **Linux subsystem** for Windows, which runs Linux tools and applications without dual booting.

## The problem
Developing for Linux from Windows required a heavy virtual machine or a second system.

## What it actually does
Runs unmodified Linux tools and applications directly on Windows.
The WSL2 kernel and graphics support (WSLg) live in linked repositories.

## How it is wired
The diagram provided only covers the repository's tooling (issues, diagnostics, distributions), not the WSL engine.
```mermaid
flowchart TD
  U["utilisateur"] --> T["ISSUE_TEMPLATE"]
  T --> W["actions GitHub"]
  W --> D["collect-networking-logs.ps1"]
  W --> C["triage/config.yml"]
  W --> V["validate-modern.py"]
  J["DistributionInfo.json"] --> W
```

## Trying it
```powershell
wsl --install
```

## Cost and gotchas
Free, Windows only. Diagnostic data is sent to Microsoft; telemetry can be disabled.

## What it is not
Not a classic virtual machine to administer, nor a Linux production environment.

## Alternatives
The README names no competitor, only the virtual machine and dual booting.

## For you
Adopt it if your workstation runs Windows: it is the simplest base for Python, Docker and MLOps tools.
