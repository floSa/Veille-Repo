# ss14Starlight/space-station-14

> **Variant of Space Station 14**, a multiplayer survival game on a space station with antagonists.

## The problem
The community wants its own mechanics and atmosphere on top of the base game.

## What it actually does
Shared logic and resource prototypes are run by the RobustToolbox engine.
The server is authoritative and records to a database; the client displays.
Integration tests and scripts support development.

## How it is wired
```mermaid
flowchart TD
  engine["RobustToolbox"] --> shared["Content.Shared"]
  proto["Resources/Prototypes"] --> shared
  shared --> server["Content.Server"]
  shared --> client["Content.Client"]
  server --> db["Content.Server.Database"]
  it["Content.IntegrationTests"] --> server
```

## Trying it
No command documented in the README; it refers to Starlight's developer documentation.

## Cost and gotchas
Free. Space Wizards code under MIT, Starlight assets under CC BY-SA 3.0 unless stated otherwise.
Bulk AI-generated contributions are refused.

## What it is not
It is not the official Space Station 14 game.
The license is not uniform: check file by file before reuse.

## Alternatives
No alternative named in the README.

## For you
Skip: a C# game, interesting as a client-server architecture but outside your scope.
