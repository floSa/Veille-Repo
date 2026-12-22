# Prayag2/drawy

> **Drawing whiteboard** in Qt and C++, now developed at KDE.

## The problem
Sketching a freehand diagram calls for a lightweight desktop tool.

## What it actually does
Judging from the code, tools create shapes, and actions go through a history with undo and redo.
The canvas does the rendering and a serializer saves the drawings.
The README only announces the move to KDE Invent.

## How it is wired
```mermaid
flowchart TD
  win["window.cpp"] --> tb["toolbar.cpp"]
  tb --> tool["tool.cpp"]
  tool --> fac["itemfactory.cpp"]
  tool --> ctrl["controller.cpp"]
  ctrl --> cmd["commandhistory.cpp"]
  cmd --> cv["canvas.cpp"]
  ctrl --> ser["serializer.cpp"]
```

## Trying it
No command documented.

## Cost and gotchas
Free, GPL-3.0. This GitHub repository is archived: follow `invent.kde.org/graphics/drawy`.

## What it is not
It is no longer the active repository.
It is not a documented collaborative service.

## Alternatives
The KDE Invent repository, pointed to by the README, is the official continuation.

## For you
Skip here, because the living code is elsewhere and this mirror no longer adds anything.
