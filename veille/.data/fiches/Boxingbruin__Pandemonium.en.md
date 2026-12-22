# Boxingbruin/Pandemonium

> **Souls-like boss game** for Nintendo 64, written in C for a game jam.

## The problem
Showing that a polished boss fight fits on an N64 console.

## What it actually does
Boss AI with several attacks, target lock, collisions, cutscenes and dialogue.
`main` starts a scene controller that chains title, credits and guardian.
Scripts build the ROM and send it to a SummerCart64.

## How it is wired
```mermaid
flowchart TD
  main["src/main.c"] --> sc["scene_controller.c"]
  sc --> guard["guardian_scene.c"]
  guard --> boss["boss_ai.c"]
  guard --> chr["character.c"]
  boss --> col["collision_system.c"]
  chr --> col
  dep["deploy.sh Makefile"] --> main
```

## Trying it
```bash
make deploy
make clean && make versioned
```

## Cost and gotchas
You need libdragon (preview), Tiny3D and a console or an emulator. GPL-3.0 code; the assets have a separate licence.

## What it is not
It is not a reusable engine.
It is not a full game: a single boss.

## Alternatives
No alternative named in the README.

## For you
Skip: retro homebrew, unrelated to your work.
