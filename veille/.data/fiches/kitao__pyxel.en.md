# kitao/pyxel

> **Retro game engine** for Python, with built-in editors, for hobbyist pixel art developers.

## The problem
Making a small retro game forces you to assemble graphics, sound, tiles and editors yourself.

## What it actually does
The core is written in Rust (graphics, audio, "cube" 3D, SDL2 platform). It is exposed to Python through a binding layer.
The Python package provides an image, tile and sound editor, as well as examples.
A WebAssembly version allows it all to run in the browser.

## How it is wired
```mermaid
flowchart TD
  PL["pyxel-core/src/platform/sdl2"] --> PC["pyxel-core/src/pyxel.rs"]
  PC --> GR["graphics.rs"]
  PC --> AU["audio.rs"]
  PB["pyxel-binding/src/lib.rs"] --> PC
  PI["python/pyxel/__init__.py"] --> PB
  ED["python/pyxel/editor"] --> PI
  WA["wasm/pyxel.js"] --> PI
```

## Trying it
No command documented in the README excerpt provided; it refers to the project's site.

## Cost and gotchas
Free, no key or account. Licence not identified by GitHub: read it before reuse.

## What it is not
Not a general-purpose engine: it aims for a retro aesthetic.
The README excerpt only contains images, installation is not described there.

## Alternatives
No alternative named in the README.

## For you
Skip for data or MLOps, as it is a game creation tool; useful only for a playful or educational project in Python.
