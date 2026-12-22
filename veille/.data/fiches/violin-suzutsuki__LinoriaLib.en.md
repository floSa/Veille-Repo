# violin-suzutsuki/LinoriaLib

> **An interface library** for Roblox: tabs, sliders and menus, for script authors.

## The problem
Building an in-game interface element by element is repetitive.
Settings and themes need to be saved.

## What it actually does
Tabs, group boxes, toggles, sliders, dropdown menus.
Automatic scrolling and dependency boxes that hide elements depending on state.
Modules add settings saving and theme management.

## How it is wired
```mermaid
flowchart TD
EX["Example.lua"] --> LL["Library.lua"]
EX --> SM["addons/SaveManager.lua"]
EX --> TM["addons/ThemeManager.lua"]
SM --> LL
TM --> LL
```

## Trying it
No command documented: the README points to `Example.lua`.

## Cost and gotchas
The README says it is used in the Linoria script hub; running third-party scripts on Roblox may violate its terms.
Last push in August 2024.

## What it is not
Not an official Roblox Studio tool.
Documentation is almost absent.

## Alternatives
None named in the README.

## For you
Skip, because it is a game script interface unrelated to data or AI.
