# streetpea/chiaki-ng

> **Free remote play client** for PlayStation 4 and 5, on computers and consoles.

## The problem
The official app does not cover all platforms, and the Chiaki project is in maintenance only.

## What it actually does
The C library `lib` implements session, Takion transport and video and audio streams.
It is shared by the Qt client, the command line, Android and Switch.
Handles the touchpad and Steam Deck specifics.

## How it is wired
```mermaid
flowchart TD
  qml["Main.qml"] --> gui["streamsession.cpp"]
  gui --> ses["lib/src/session.c"]
  cli["cli/src/main.c"] --> ses
  and["chiaki-jni.c"] --> ses
  ses --> sc["streamconnection.c"]
  sc --> tak["takion.c"]
```

## Trying it
```bash
winget install --id=StreetPea.chiaki-ng -e
brew install --cask streetpea/streetpea/chiaki-ng
```

## Cost and gotchas
A PlayStation console and a PSN account; AGPL-3.0.
Download only from the listed official sources; chiaki-ng.com is not run by the project.

## What it is not
Not an emulator: the console runs the game.
Not endorsed by Sony.

## Alternatives
- Chiaki: the original project, now in maintenance only.

## For you
Skip for work purposes: a remote game client.
