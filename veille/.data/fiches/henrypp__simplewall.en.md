# henrypp/simplewall

> **Windows tool to filter the network application by application, aimed at advanced users.**

## The problem
Seeing and blocking each program's outgoing connections on Windows is tedious.
Telemetry and chatty software go unnoticed.

## What it actually does
Configures the Windows Filtering Platform, without touching the Windows firewall.
Blocks everything by default, then applies global or per-application rules (IP, CIDR ranges, ports).
Logs and notifies dropped packets, handles WSL, the Store and services.

## How it is wired
```mermaid
flowchart TD
  MAIN["src/main.c"] --> PRO["src/profile.c"]
  EDI["src/editor.c"] --> PRO
  XML["bin/profile_internal.xml"] --> PRO
  PRO --> WF["src/wfp.c"]
  WF --> LOG["src/log.c"]
  LOG --> NOT["src/notifications.c"]
```

## Trying it
```bash
simplewall.exe -install -temp
simplewall.exe -uninstall
```

## Cost and gotchas
Administrator rights required; blocking everything by default can cut off services, including Windows Update.
The filters stay active after closing and even after uninstalling as long as you do not disable them.

## What it is not
Not an interface to the Windows firewall.
Not a mainstream tool, and no integration with the Windows Security Center.

## Alternatives
None cited in the README.

## For you
Useful if you work on Windows and want to control what your tools send; no direct link with data or MLOps.
