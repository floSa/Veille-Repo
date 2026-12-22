# esx-framework/esx_core

> **Role-play framework** in Lua for FiveM server administrators.

## The problem
A FiveM role-play server needs a common base for characters, inventory and access. Rewriting it for every server is expensive.

## What it actually does
The `es_extended` core is loaded by `server.cfg` and complemented by the inventory, multi-character and whitelist resources. SQL scripts initialise the database. The README is limited to the title.

## How it is wired
```mermaid
flowchart TD
  cfg["server.cfg"] --> ext["es_extended"]
  ext --> lib["esx_lib"]
  inv["esx_inventory"] --> ext
  multi["esx_multicharacter"] --> ext
  wl["esx_whitelist"] --> ext
  sql["[SQL]/legacy.sql"] --> ext
```

## Trying it
No documented command in the README.

## Cost and gotchas
You need a FiveM server and a SQL database. No licence declared: reuse is not explicitly allowed.

## What it is not
It is neither a standalone game nor a documented turnkey server: these are resources for FiveM.

## Alternatives
None named in the README.

## For you
Skip: this is video game work in Lua, with no licence or documentation, and no link with data.
