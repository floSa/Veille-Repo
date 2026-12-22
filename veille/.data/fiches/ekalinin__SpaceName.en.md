# ekalinin/SpaceName

> **Hammerspoon Spoon** that names macOS desktops in the menu bar and switches between them.

## The problem
macOS does not let you name spaces or find your windows again after a restart.

## What it actually does
Shows the name or number of the space, with switching by menu or shortcut.
Saves and restores the positions of all windows on all screens.
Everything lives in `init.lua`, with a test against a simulated API.

## How it is wired
```mermaid
flowchart TD
  RM["README.md"] --> IL["init.lua"]
  MK["Makefile"] --> TL["tests/test.lua"]
  TL --> IL
  IL --> HS["API hs Hammerspoon"]
  IL --> JS["SpaceName.windows.json"]
```

## Trying it
```bash
git clone https://github.com/ekalinin/SpaceName.git ~/.hammerspoon/Spoons/SpaceName.spoon
make test
```

## Cost and gotchas
You need Hammerspoon, and LuaJIT for the test. Changes go through Mission Control: do not touch keyboard or mouse while saving.

## What it is not
Only works on macOS.
Windows stay on their space; full-screen spaces are ignored.

## Alternatives
No alternative named in the README.

## For you
Worth watching if you work on a Mac with several desktops per project; otherwise nothing to gain.
