# overextended/ox_lib

> FiveM **development library** with Lua utilities and web interface components.

## The problem
Every FiveM resource rewrites menus, notifications, progress bars and common utilities.

## What it actually does
Client, server and shared Lua modules cover callbacks, zones, asset loading and commands. A React interface displays menus, dialogs and notifications. An npm package exposes the same functions in TypeScript.

## How it is wired
```mermaid
flowchart TD
  manifest["fxmanifest.lua"] --> init["init.lua"]
  init --> res["resource/init.lua"]
  res --> imports["imports/"]
  res --> bridge["interface/client/main.lua"]
  bridge --> web["web/src/App.tsx"]
  ts["package/common"] --> web
```

## Trying it
No command documented in the README: a release archive and an npm package `@overextended/ox_lib` are offered.

## Cost and gotchas
You need a FiveM server. LGPL-3.0 licence and a contribution agreement to sign to take part.

## What it is not
It is not a complete role-play framework, and it is of no use outside FiveM.

## Alternatives
None named in the README.

## For you
Skip: game server tooling, no data use.
