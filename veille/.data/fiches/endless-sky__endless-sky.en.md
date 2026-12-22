# endless-sky/endless-sky

> **2D sandbox space exploration and trading game, written in C++.**

## The problem
No professional problem: it is a game, in the lineage of Elite and Escape Velocity.

## What it actually does
Lets you trade, carry passengers, run missions and upgrade your ship.
Offers a main storyline and side missions at the player's choice.
The universe is described in text files that the C++ engine reads.

## How it is wired
```mermaid
flowchart TD
  DATA["data"] --> SRC["source"]
  SRC --> SHD["source/shader"]
  SRC --> AUD["source/audio"]
  SHD --> GLS["shaders"]
  CM["CMakeLists.txt"] --> SRC
  TST["tests"] --> SRC
```

## Trying it
No documented command in the README: download via GitHub, Steam, GOG or Flathub.

## Cost and gotchas
Free; code under GPL-3.0, artwork in the public domain or under Creative Commons licences.
OpenGL 3 recommended, 750 MB of RAM minimum.

## What it is not
Not a generic game engine.

## Alternatives
No alternative named in the README.

## For you
Skip on the professional side: a game, possibly an example of content driven by data files.
