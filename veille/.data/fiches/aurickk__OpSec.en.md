# aurickk/OpSec

> **Client-side Fabric mod** that limits the tracking and identification of players by servers.

## The problem
A server can guess the installed mods or probe the local network through resource packs and translation keys.

## What it actually does
Blocks pack redirects to local addresses, isolates the cache per account, protects key resolution, filters channels and known packs, handles chat signing and turns off telemetry. It can also make the client pass for a vanilla client, and manages several accounts with session tokens.

## How it is wired
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> STONE["stonecutter.gradle"]
  BG["build.gradle"] --> STONE
  STONE --> VER["versions/*/gradle.properties"]
  VER --> CLI["src/client"]
  MAIN["src/main"] --> CLI
```

## Trying it
```bash
git clone https://github.com/aurickk/OpSec.git
cd OpSec
./gradlew build
```

## Cost and gotchas
Java 17, 21 or 25 depending on the version, Fabric Loader and Fabric API. Booby-trapped versions are circulating: only download from official sources. Session tokens imported or exported as JSON are sensitive.

## What it is not
It is not a tool to get around rules or bans, according to its author, even though the vanilla disguise could lend itself to it. The repository is archived and the author says they built it with an AI.

## Alternatives
- ExploitPreventer: basic protection that some prefer, compatible with OpSec.

## For you
Skip: archived repository, specific to Minecraft; only the list of tracking techniques has documentary value.
