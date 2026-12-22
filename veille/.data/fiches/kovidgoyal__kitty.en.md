# kovidgoyal/kitty

> **GPU-accelerated**, cross-platform terminal, for people who live on the command line.

## The problem
Classic terminals render slowly and offer few extensions.

## What it actually does
Based on the code: a terminal emulator in C, Python and Go, rendered with shaders.
Extensions called "kittens" (diff, clipboard) and shell integration.

## How it is wired
```mermaid
flowchart TD
  CFG["config.py"] --> M["main.py"]
  IN["keys.c"] --> I["input.c"]
  CH["child.c"] --> M
  M --> GL["gl.c"]
  M --> K["kittens"]
  SH["shell-integration"] --> CH
```

## Trying it
No documented command in the README: see the site sw.kovidgoyal.net/kitty.

## Cost and gotchas
Free, under GPL-3.0. GPU rendering required, to be checked on a virtual or remote machine.

## What it is not
Not a shell. The README is very short and details neither installation nor features.

## Alternatives
None named in the README.

## For you
Worth watching: a possible everyday comfort, to test on your system before switching.
