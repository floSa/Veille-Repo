# awesomeWM/awesome

> **An X11 window manager** configurable in Lua, for advanced Linux users.

## The problem
Desktop environments leave little control over window placement.

## What it actually does
A C core handles X11 events and exposes clients and buttons to Lua.
The libraries in `lib/` handle placement, widgets and notifications, configured by `awesomerc.lua`.
The README contains only a pointer to a documentation file.

## How it is wired
```mermaid
flowchart TD
  main["awesome.c"] --> ev["event.c"]
  main --> lua["luaa.c"]
  ev --> client["objects/client.c"]
  lua --> client
  rc["awesomerc.lua"] --> awful["lib/awful"]
  awful --> wibox["lib/wibox"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, GPL-2.0; requires X11 and time to write your configuration.

## What it is not
It is not a Wayland compositor nor a complete desktop environment.

## Alternatives
No alternative named in the README.

## For you
Skip: Linux workstation comfort, unrelated to data, and of little relevance under WSL.
