# pmmp/PocketMine-MP

> Minecraft Bedrock server written in PHP, extensible through plugins for custom games.

## The problem
The official server is poorly suited to custom game rules.
You need a base with a plugin API to write them.

## What it actually does
Starts from `src/PocketMine.php` and coordinates everything in `src/Server.php`.
Discovers and loads plugins that listen to game events.
Handles Bedrock sessions, multiple worlds, resource packs and a UDP query responder.

## How it is wired
```mermaid
flowchart TD
  BOOT["PocketMine.php"] --> SRV["Server.php"]
  SESS["NetworkSessionManager.php"] --> PROTO["network/mcpe"]
  QRY["QueryHandler.php"] --> SRV
  PM["PluginManager.php"] --> SRV
  PM --> EVT["HandlerListManager.php"]
  WORLD["ChunkManager.php"] --> BLK["src/block"]
```

## Trying it
No command documented in the README, which points to the documentation and a Docker image.

## Cost and gotchas
Free, hosting is on you. The real requirement is a PHP environment.
The catalog lists the repository as archived, despite a README that announces continuous updates.

## What it is not
Not a vanilla survival server: world generation, redstone and mob AI are missing.
The project is neither approved by Mojang nor affiliated with it.

## Alternatives
No repository named; the README recommends the official Bedrock server for vanilla survival.

## For you
Skip it: a PHP game server, archived, with nothing to offer data or AI work.
