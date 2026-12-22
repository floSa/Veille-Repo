# pygame/pygame

> **Python library for writing 2D games and multimedia applications on top of SDL.**

## The problem
Managing window, drawing, sound and input directly with SDL requires C.
A Python beginner cannot do it alone.

## What it actually does
Draws in 2D (images, rectangles, polygons), plays WAV, MP3 and OGG, reads keyboard, mouse and gamepads.
Handles sprites and collisions, with example games included.
C code on SDL exposed to Python, NumPy optional.

## How it is wired
```mermaid
flowchart TD
  SETUP["setup.py"] --> BC["buildconfig"]
  BC --> SC["src_c"]
  SC --> SP["src_py/__init__.py"]
  STUB["gen_stubs.py"] --> SP
  SP --> EX["examples"]
  SP --> TEST["test"]
```

## Trying it
```bash
pip install pygame
python3 -m pygame.examples.aliens
```

## Cost and gotchas
The README states LGPL 2.1 (`docs/LGPL.txt`), but the catalog records no license: to be confirmed.
Last push more than a year ago.

## What it is not
Not a game engine with an editor or 3D.
Not mobile or web oriented according to the README.

## Alternatives
None cited in the README.

## For you
Useful for visualizing a simulation or a 2D reinforcement learning environment, while watching the maintenance pace.
