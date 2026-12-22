# Goob-Station/Goob-Station

> **Fork of Space Station 14** with its own mechanics, for players and contributors.

## The problem
A community server wants its own content without forking the engine.

## What it actually does
It is a content pack loaded by the client and the server.
The `Content.Goobstation.*` modules complement client, server and shared code.
The content definitions live in `Resources/`.

## How it is wired
```mermaid
flowchart TD
  A["RobustToolbox"] --> B["Content.Shared"]
  B --> C["Content.Server"]
  B --> D["Content.Client"]
  E["Content.Goobstation.Shared"] --> F["Content.Goobstation.Server"]
  C --> F
  G["Resources/Prototypes"] --> B
  C --> H["Content.Server.Database"]
```

## Trying it
```bash
git clone https://github.com/Goob-Station/Goob-Station
cd Goob-Station
python RUN_THIS.py
```

## Cost and gotchas
You need to compile the C# solution (.NET). The README carries an AGPL header, but the catalogue identifies no license.
AI-generated contributions are refused.

## What it is not
It is not the base for creating your own game: the README points to Space Station 14.

## Alternatives
None other than the main Space Station 14 repository.

## For you
Skip, as it is game development in C#, and AI-assisted contributions are excluded there.
