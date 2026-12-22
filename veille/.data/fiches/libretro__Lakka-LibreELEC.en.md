# libretro/Lakka-LibreELEC

> Lightweight Linux **distribution** that turns a small computer into a retro game console.

## The problem
Configuring emulators yourself on a small machine takes a long time.

## What it actually does
Built on RetroArch: you copy your ROMs to the SD card, plug in a gamepad and play.
Offers rewind, gamepad hot-plugging and video streaming.
The repository is a build system that compiles packages into an image for the chosen board.

## How it is wired
```mermaid
flowchart TD
  MK["Makefile et build_all.sh"] --> SC["scripts"]
  MK --> DI["distributions/Lakka"]
  DI --> PJ["projects/RPi et Rockchip"]
  DI --> PL["packages/lakka"]
  PL --> PS["packages/sysutils"]
  TL["tools/mkpkg"] --> PL
```

## Trying it
No documented command. Follow the instructions at lakka.tv/get.

## Cost and gotchas
Free, hardware to buy.
Some emulators forbid commercialization, and ROMs raise a rights problem.

## What it is not
Not a game catalog.
No overall license detected on this repository.

## Alternatives
None named in the README.

## For you
Skip it: a retro hobby unrelated to data or ML.
