# pygame-community/pygame-ce

> **Community fork of pygame** for writing games and multimedia applications in Python.

## The problem
Managing window, sound, images and input directly with SDL is tedious, and the original pygame was evolving little.

## What it actually does
C modules on top of SDL exposed to Python: drawing, fonts, mixing, images, events.
Pygame's former core developers maintain it, with more frequent releases.

## How it is wired
```mermaid
flowchart TD
  MB["meson.build"] --> SRC["src_c : modules C"]
  BC["buildconfig"] --> MB
  SRC --> PY["src_py : paquet pygame"]
  SD["_sdl2"] --> PY
  TEST["test"] --> PY
```

## Trying it
```bash
python3 -m venv venv
source venv/bin/activate
pip install pygame-ce
python -m pygame.docs
```

## Cost and gotchas
Free, CPython 3.11 minimum. The README states LGPL 2.1 whereas the catalog sees no license: to be confirmed.
Do not install it alongside `pygame` in the same environment without checking.

## What it is not
It is not a complete game engine with an editor.
Building from source requires the SDL dependencies.

## Alternatives
- pygame: the original project, if a dependency requires it.

## For you
Keep an eye on it for simulation or reinforcement learning environments with rendering, because it installs with pip and stays simple.
