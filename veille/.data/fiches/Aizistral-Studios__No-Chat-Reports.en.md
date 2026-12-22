# Aizistral-Studios/No-Chat-Reports

> A **Minecraft mod** that strips message signatures to prevent chat reporting.

## The problem
Since version 1.19, every message is signed and tied to the Microsoft account.
Some players and servers reject this reporting.

## What it actually does
It works on Fabric and Forge, client side, server side or both, with different behaviour in each case.
It removes signatures, disables client-side telemetry and offers chat encryption.
Configuration is in JSON files.

## How it is wired
```mermaid
flowchart TD
  GP["gradle.properties"] --> B["build.gradle"]
  B --> SRC["src/main"]
  SRC --> F["forge/src"]
  SRC --> N["neoforge/src"]
  CL["docs/CHANGELOG.md"] --> H["docs/changelog.html"]
```

## Trying it
No command documented: download the version matching the mod loader and the game version.

## Cost and gotchas
Free. A server with `enforce-secure-profile` enabled limits or refuses unsigned clients. Some plugins imitate the name with no link to the author.

## What it is not
Not a forced bypass: on the client side, it remains subject to what the server allows.
It is not complete anonymity.

## Alternatives
None cited in the README for the same use.

## For you
Skip it, as it is a game mod unrelated to data or AI.
