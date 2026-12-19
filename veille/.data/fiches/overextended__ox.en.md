# overextended/ox

> Lua and TypeScript toolbox for FiveM server developers, compatible with ESX and QBCore.

## The problem
FiveM resources repeat the same code (menus, callbacks, zones) and often depend on an imposed framework.

## What it actually does
Provides an `imports/` library and Lua resources (callbacks, zones, menus, logs). A React interface in `web/` serves the menus. A TypeScript server core (`src/`) handles the database and anticheat. `package/` publishes the types on npm. Downloaded as a zip from the releases.

## How it is wired

```mermaid
flowchart TD
  A["init.lua"] --> B["resource/server.lua"]
  A --> C["resource/client.lua"]
  D["imports/"] --> B
  C --> E["web/src/App.tsx"]
  B --> F["src/server.ts"]
  F --> G["src/database/server/sqlite.ts"]
```

## Trying it
No documented command. The README points to an archive: https://github.com/overextended/ox_lib/releases/latest/download/ox_lib.zip and to the npm package `@overextended/ox_lib`.

## Cost and gotchas
Free. Requires an existing FiveM server. LGPL-3.0 licence and a contribution agreement (CLA) to read before contributing.

## What it is not
Not a complete game framework: it coexists with ESX or QBCore. It is useless outside FiveM.

## Alternatives
No alternative named in the README.

## For you
Ignore: FiveM game-server tooling, unrelated to data, AI or MLOps work.
