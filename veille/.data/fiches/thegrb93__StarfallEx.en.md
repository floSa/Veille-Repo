# thegrb93/StarfallEx

> **Sandboxed Lua scripting environment for Garry's Mod, aimed at in-game creators.**

## The problem
Running player scripts in a game exposes the server.
What these scripts can call must be limited.

## What it actually does
The editor sends the code to the preprocessor and then to `instance.lua`.
Only the libraries allowed by the permissions are exposed.
Entities such as the processor and the screen carry the scripts.

## How it is wired
```mermaid
flowchart TD
  ED["editor/editor.lua"] --> PRE["preprocessor.lua"]
  PRE --> INS["instance.lua"]
  PERM["permissions/core.lua"] --> INS
  INS --> LIB["libs_sh, libs_cl, libs_sv"]
  PROC["starfall_processor"] --> INS
```

## Trying it
```bash
git clone https://github.com/thegrb93/StarfallEx "C:\path\to\Steam\steamapps\common\GarrysMod\garrysmod\addons\starfallex"
```

## Cost and gotchas
Free, but you need Garry's Mod. Subscribing through the Workshop is the first method offered.

## What it is not
It is not a standalone Lua interpreter.
The README does not describe the sandbox guarantees.

## Alternatives
None cited in the README.

## For you
Skip: a game tool, at best an example of a Lua sandbox.
