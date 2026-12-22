# doldecomp/melee

> Faithful **decompilation** of Super Smash Bros Melee rebuilding the binary, for modders and reverse engineers.

## The problem
Modifying or studying the game without source code means working on the binary.

## What it actually does
Rebuilds `main.dol` from C sources, using the original DOL that you extract from your disc.
The binary can be shifted: code can be added or removed.
Python tools help decompile functions and compare with objdiff.

## How it is wired
```mermaid
flowchart TD
  orig["orig/GALE01"] --> conf["configure.py"]
  cfg["config/GALE01"] --> conf
  conf --> melee["src/melee"]
  melee --> sysd["src/sysdolphin"]
  sysd --> dolphin["libs/dolphin"]
  melee --> msl["src/MSL"]
  chk["tools/check"] --> melee
```

## Trying it
```bash
git clone https://github.com/doldecomp/melee.git --depth=1
python configure.py
ninja
```

## Cost and gotchas
Free, with no declared licence. You need a copy of the game (US version 1.02) and Dolphin.
Ninja required, plus Wine or Game Porting Toolkit outside Windows depending on the platform.

## What it is not
Not a game playable on its own: no content is provided.
Not a PC port.

## Alternatives
- encounter/objdiff: comparison tool to use alongside, not a substitute.

## For you
Skip it: fascinating reverse engineering, with no data / AI spin-off.
