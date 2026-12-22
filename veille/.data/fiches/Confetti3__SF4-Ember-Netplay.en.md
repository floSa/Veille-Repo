# Confetti3/SF4-Ember-Netplay

> **Adds online rollback to Ultra Street Fighter IV on Steam.**

## The problem
The game's original online play offers no rollback.
Playing with several people in the same room is limited.

## What it actually does
Lobbies of up to 16 people, with a queue, spectators and chat.
Training with a frame counter, replays and tournaments.
Automatic relay when the direct connection fails.

## How it is wired
```mermaid
flowchart TD
  UI["src/ui"] --> NET["src/netplay"]
  HOOK["src/sf4e"] --> NET
  NET --> RUST["rust/sf4-net"]
  RUST --> SRV["server/ember"]
  SRV --> ROOMS["server/ember-rooms"]
  CM["CMakeLists.txt"] --> HOOK
```

## Trying it
No command documented in the README: install the setup.exe then run `Launcher.exe`.

## Cost and gotchas
Windows 10 x64 and your own copy of the game. All players in a room must have the same version, and the antivirus may flag the tool.

## What it is not
An unofficial port of sf4e, unaffiliated with Capcom or Valve.
The README still calls it experimental.

## Alternatives
None cited; sf4e is the original project.

## For you
Skip: a game tool.
