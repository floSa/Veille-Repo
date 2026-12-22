# NsCDE/NsCDE

> Retro desktop environment in the CDE style, built on FVWM, for Unix users.

## The problem
Modern desktops do not suit those who miss CDE, which has itself aged.

## What it actually does
Configures FVWM with FvwmScript programs, Python and Korn Shell scripts.
Provides GTK and Qt themes, icons, palettes and wallpapers to unify the look.
Installs by default in /usr/local, with settings in ~/.NsCDE.

## How it is wired
```mermaid
flowchart TD
  CF["configure.ac"] --> MK["Makefile.am"]
  MK --> BIN["bin/nscde"]
  XDG["xdg/"] --> BIN
  BIN --> LIB["lib/scripts, lib/python"]
  LIB --> FM["lib/fvwm-modules"]
  TOOLS["nscde_tools"] --> LIB
  PAL["data/palettes"] --> TOOLS
```

## Trying it
No installation command documented in the excerpt; the documentation is under share/doc/NsCDE/.

## Cost and gotchas
Unix with X11. The author mentions a long pause and Firefox and Thunderbird themes that no longer match.

## What it is not
Not aimed at beginners or the general public, according to the author.

## Alternatives
No repository named in the README.

## For you
Skip: desktop customisation, unrelated to your job.
