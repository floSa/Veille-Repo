# raysan5/raylib

> Simple **C library** for game programming, for prototyping, tools and teaching.

## The problem
Opening a window, drawing and playing a sound in C requires assembling several libraries.

## What it actually does
Window, input, 2D and 3D drawing, textures, fonts, animated models and audio.
No external dependency, with OpenGL or software rendering.
Bindings to many languages and over 220 examples.

## How it is wired
```mermaid
flowchart TD
  A["raylib.h"] --> C["rcore.c"]
  A --> M["rmodels.c"]
  A --> S["raudio.c"]
  C --> P["src/platforms"]
  C --> G["rlgl.h"]
  M --> G
  P --> SW["rlsw.h"]
```

## Trying it
No install command in the README: binaries in the releases and instructions in the wiki.

## Cost and gotchas
Free, permissive zlib license. A C compiler is needed. No classic API documentation, only a cheatsheet and the examples.

## What it is not
Not a game engine with an editor. A single window by default, no right-to-left text or emojis.

## Alternatives
None named in the README.

## For you
Skip: a game graphics library, unless you have a one-off need for a visual simulation.
