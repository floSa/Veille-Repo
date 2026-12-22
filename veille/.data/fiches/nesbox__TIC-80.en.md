# nesbox/TIC-80

> **Fantasy computer** for creating, playing and sharing small retro games, with built-in editors.

## The problem
Making a small game means assembling a code editor, sprite tool, sounds and export for each platform.
Without fixed constraints, a hobby project easily sprawls.

## What it actually does
Integrates editors for code, sprites, maps, sound effects, music and a console, under fixed constraints (240x136, 16 colours, 4 channels).
Games are cartridges runnable on popular platforms.
Several languages: Lua, Javascript, Python, Ruby, Wren, Fennel, Janet and others.
Up to four gamepads, keyboard and mouse.

## How it is wired
```mermaid
flowchart TD
  A["src/system/sdl/main.c"] --> D["src/studio/studio.c"]
  D --> E["src/studio/editors/code/code.c"]
  D --> H["src/core/core.c"]
  H --> K["src/tic.c"]
  K --> L["src/cart.c"]
  H --> M["src/api/lua.c"]
```

## Trying it
```bash
git clone --recursive https://github.com/nesbox/TIC-80 && cd TIC-80/build
cmake -DBUILD_WITH_ALL=On .. && cmake --build . --parallel
```
Binaries are also available on the Releases page.

## Cost and gotchas
Free; the Pro version is sold on itch.io but can also be built from source.
Building requires CMake, Ruby and system libraries that vary by distribution.

## What it is not
It is not a general-purpose game engine: resolution, palette and audio are deliberately limited.
The Linux arm64 and iOS builds are unofficial.

## Alternatives
not documented in the README.

## For you
Skip it for a data or AI profile: a creative and educational sandbox, unrelated to models or data.
