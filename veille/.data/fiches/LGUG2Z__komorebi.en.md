# LGUG2Z/komorebi

> **Tiling window manager** for Windows, driven from the command line.

## The problem
Arranging many windows with the mouse on Windows wastes time.

## What it actually does
It extends the Windows 10 and later window manager with workspaces and layouts.
The `komorebic` CLI is bound to shortcuts via `whkd` or AutoHotKey.
Events and messages are exposed through sockets, pipes or TCP.

## How it is wired
```mermaid
flowchart TD
  WL["winevent_listener.rs"] --> PE["process_event.rs"]
  PE --> WM["window_manager.rs"]
  KC["komorebic/src/main.rs"] --> PC["process_command.rs"]
  PC --> WM
  WM --> MO["monitor.rs"]
  WM --> BM["border_manager"]
```

## Trying it
```powershell
komorebic.exe subscribe-socket <your socket name>
```
Installation goes through scoop, winget or the sources, with no command in the README.

## Cost and gotchas
Use at work requires a paid commercial licence; redistribution forbidden. A message appears on MDM-managed devices.

## What it is not
Not open source software in the usual sense.
Nothing for Linux in this repository.

## Alternatives
- GlazeWM: another tiling manager for Windows cited in the acknowledgements.

## For you
Skip at work: the licence forbids professional use without a subscription.
