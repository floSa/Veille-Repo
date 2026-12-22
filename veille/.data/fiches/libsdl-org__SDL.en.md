# libsdl-org/SDL

> **Cross-platform C library** for access to graphics, sound and input, for games and emulators.

## The problem
Writing windows, audio and gamepad support for each system requires just as much specific code.

## What it actually does
Exposes a single API (`include/SDL3`) with many backends per platform.
Covers video, 2D rendering, GPU API, audio, input, files and threads.
Gamepad handling relies on HIDAPI.

## How it is wired
```mermaid
flowchart TD
  API["include/SDL3"] --> CORE["src/SDL.c"]
  CORE --> VID["src/video"]
  CORE --> AUD["src/audio"]
  CORE --> INP["src/joystick"]
  VID --> REN["src/render"]
  VID --> GPU["src/gpu"]
  INP --> HID["src/hidapi"]
```

## Trying it
No documented command in the README; see INSTALL.md.

## Cost and gotchas
Free, zlib license. Native compilation per platform.

## What it is not
Not a game engine.
The current branch is SDL3: don't assume compatibility with SDL2.

## Alternatives
No alternative named in the README.

## For you
Skip it for data, as it only serves native multimedia; it shows up indirectly in some visualization or simulation libraries.
