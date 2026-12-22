# Rhythia/Client

> **Free rhythm game** in Godot and C#, where the mouse moves across a 3x3 grid.

## The problem
Players want a free and moddable mouse rhythm game.
The other clients named Rhythia are not affiliated with this project.

## What it actually does
Offers two clients: a maintained rewrite, in early testing, and the old abandoned Nightly.
Loads maps, skins and replays from a separate user folder.
The Godot scenes load the C# game, interface and map scripts.

## How it is wired
```mermaid
flowchart TD
  PG["project.godot"] --> SC["scenes"]
  SC --> GA["scripts/game"]
  SC --> UI["scripts/ui"]
  GA --> MP["scripts/map"]
  GA --> UT["scripts/util"]
  UD["user : skins, maps"] --> MP
```

## Trying it
```bash
cd $HOME/Downloads
unzip -d Rhythia linux.zip
cd Rhythia
./Rhythia.x86_64
```

## Cost and gotchas
Free; Windows requires the Visual C++ redistributable. Maps are not included.
Developing requires Godot 4.7 .NET, .NET SDK 10 and Git LFS.

## What it is not
No link with CAPO Games, Steam Rhythia or rhythia.com.
Cloning the repository is not the way to play.

## Alternatives
None cited in the README.

## For you
Skip: it is a game, with no reusable building block for data or MLOps.
