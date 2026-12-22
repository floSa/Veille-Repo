# Polytoria/polytoria-game

> **Multiplayer 3D game platform on Godot, for creating and publishing worlds.**

## The problem
Creating a multiplayer game forces you to build the networking, state synchronisation and hosting.

## What it actually does
Provides creation tools with a server-client architecture and state replication.
Game scripts are written in Luau.
Worlds are published on polytoria.com, accessible on Windows, macOS and Linux; mobile is announced.
The engine is in C# on Godot, with code generation for synchronisation.

## How it is wired
```mermaid
flowchart TD
  SCN["Polytoria/scenes entry.tscn"] --> SCR["Polytoria/scripts"]
  SCR --> RES["Polytoria/resources"]
  SCR --> ADD["Polytoria/addons"]
  SG["Polytoria.SourceGen"] --> PS["PropSyncGenerator.cs"]
  PS --> SCR
  UT["Polytoria.Tests"] --> SCR
  DM["dm-tests/scripts"] --> SCR
```

## Trying it
No documented commands. The README points to polytoria.com to create an account and download the client.

## Cost and gotchas
Account required on the platform; the README documents neither pricing nor building from source.
571 open issues.

## What it is not
Not a standalone engine: it relies on Godot and on the polytoria.com service.
The MPL-2.0 licence requires sharing modifications to covered files.

## Alternatives
No alternative repository named in the README.

## For you
Skip: it is a game platform, unrelated to data, AI or MLOps.
