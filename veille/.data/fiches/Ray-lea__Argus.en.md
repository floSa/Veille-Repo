# Ray-lea/Argus

> Windows **task manager** in Rust, with history and sensors, for demanding users.

## The problem
The Windows task manager keeps only one minute of history.
It shows neither CPU temperature nor disk health.

## What it actually does
Process list and tree, per-core curves, network, disks (SMART) and graphics card.
30 days of history, search for the process locking a file, connections by port.
Read-only MCP access for a local AI client, disabled by default.

## How it is wired
```mermaid
flowchart TD
  G["src-gpui"] --> V["argus-view-logic"]
  V --> A["argus-app"]
  A --> C["argus-core"]
  S["argus-service"] --> C
  A --> S
  U["argus-update-signature"] --> A
```

## Trying it
```powershell
.\start.bat
.\start.bat build
```

## Cost and gotchas
Windows 10 22H2 minimum, DirectX 11. CPU temperature requires a PawnIO kernel driver.
The published versions are not yet Authenticode signed.

## What it is not
Not cross-platform, nor a server monitoring tool.
The speed measurements come from the author; repository created in October 2026, so there is little track record.

## Alternatives
No alternative named apart from the Windows task manager.

## For you
Keep an eye on it: the MCP access can help diagnose a training workstation, but the project is very young.
