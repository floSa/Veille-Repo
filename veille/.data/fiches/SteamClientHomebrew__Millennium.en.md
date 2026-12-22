# SteamClientHomebrew/Millennium

> **Steam client modding framework** to add themes and extensions, on Windows and Linux.

## The problem
The Steam client does not natively allow deep customization.

## What it actually does
A C++ core loads Lua backends and a TypeScript frontend.
Live CSS editor, extensions with full control of Steam.
Blocks Steam's analytics and crash reports.

## How it is wired
```mermaid
flowchart TD
  CMK["CMakeLists.txt"] --> MAIN["src/millennium.cc"]
  MAIN --> ENG["src/engine"]
  ENG --> LUA["src/lua_host"]
  ENG --> TS["src/typescript"]
  TS --> LOC["src/locales"]
  CMK --> PKG["packages/arch, nix"]
```

## Trying it
No command documented in the README; see the installation guide and BUILDING.md.

## Cost and gotchas
Free. Extensions have total control over Steam: only install from trusted sources.

## What it is not
Not a Valve product; a Steam update can break it.

## Alternatives
None named in the README.

## For you
Game customization, no professional use.
