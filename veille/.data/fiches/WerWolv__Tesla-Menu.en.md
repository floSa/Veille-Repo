# WerWolv/Tesla-Menu

> **Overlay menu** for a modded Switch console, loaded by nx-ovlloader.

## The problem
Without a menu, you cannot choose which homebrew overlay to display.

## What it actually does
It lists the `.ovl` files in the `/switch/.overlays` folder and loads the one you choose.
An overlay is a renamed `.nro` file.

## How it is wired
```mermaid
flowchart TD
  SUB[".gitmodules"] --> MK["Makefile"]
  SRC["source/main.cpp"] --> MK
  LOGO["data/logo.bin"] --> MK
  MK --> OVL["overlay .ovl"]
  LOAD["nx-ovlloader"] --> OVL
```

## Trying it
No command documented.

## Cost and gotchas
Free, but assumes a Switch able to run homebrew, and nx-ovlloader. No push since 2023.

## What it is not
Not a piracy tool on its own, nor software for an unmodded console.

## Alternatives
None cited in the README.

## For you
Skip, since it is an inactive console homebrew with no link to your job.
