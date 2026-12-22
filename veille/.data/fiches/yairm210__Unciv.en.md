# yairm210/Unciv

> **Open-source remake of Civilization V** for Android and desktop, lightweight and moddable.

## The problem
The original game is paid, heavy and not very open to deep modifications.

## What it actually does
A 4X strategy game written with LibGDX, which aims to reproduce the mechanics of Civ V.
The logic lives in a shared module, with Android and desktop layers and a multiplayer server.
The rules are driven by JSON files, which serves mods.
It also runs in Docker, accessible from a browser via VNC.

## How it is wired
```mermaid
flowchart TD
  android["Android App Layer"] --> logic["Logic & Simulation"]
  desktop["Desktop App Layer"] --> logic
  logic --> models["Data Models"]
  json["JSON Parsers / Mod Support"] --> models
  android --> server["Server Multiplayer Engine"]
  desktop --> server
```

## Trying it
```bash
docker run -d -p 6901:6901 -p 5901:5901 ghcr.io/yairm210/unciv
brew update && brew install unciv
java -jar Unciv.jar
```

## Cost and gotchas
Free. The jar requires Java and goes out of date quickly; prefer package managers.
The Docker image exposes VNC with the password `headless`: do not publish it on an open network.

## What it is not
No graphics or soundtrack comparable to the original game.
No feature absent from Civ V in the base game, no iOS and no Steam.

## Alternatives
No alternative repository named in the README.

## For you
Skip it: it is a game; only a project for an agent playing a 4X would find a testbed here, and the README offers no API for that.
