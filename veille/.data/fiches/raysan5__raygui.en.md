# raysan5/raygui

> **Immediate-mode graphical interface** in a single C file, for building tools with raylib.

## The problem
Adding a few buttons to a C tool does not justify a large interface library.

## What it actually does
Over 25 controls in `raygui.h`, with no retained state.
Styles loadable at runtime, built-in 1-bit icon pack.
Adaptable to other engines in standalone mode.

## How it is wired
```mermaid
flowchart TD
  icons["raygui_icons.h"] --> rg["src/raygui.h"]
  styles["styles"] --> rg
  rg --> suite["controls_test_suite"]
  rg --> sel["style_selector"]
  rg --> alone["standalone"]
```

## Trying it
```bash
mv src/raygui.h src/raygui.c
gcc -o raygui.so src/raygui.c -shared -fpic -DRAYGUI_IMPLEMENTATION -lraylib -lGL -lm -lpthread -ldl -lrt -lX11
mv src/raygui.c src/raygui.h
```

## Cost and gotchas
Free, Zlib. Version 5.0 breaks the API; the master branch follows raylib's.

## What it is not
It is not an application framework or a web interface.

## Alternatives
None named in the README.

## For you
Skip: a C tool for games and graphical utilities, far from a Python stack.
