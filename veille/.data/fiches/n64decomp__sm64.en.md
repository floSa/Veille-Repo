# n64decomp/sm64

> **C decompilation of Super Mario 64, for reverse-engineering and porting enthusiasts.**

## The problem
Understanding or modifying an N64 game distributed only as a binary is very hard.
Without source, neither porting nor study is possible.

## What it actually does
Provides code that recompiles to bit-identical ROMs (jp, us, eu, sh, cn versions).
Assets are extracted from a ROM that you supply.
Naming and documentation of the code are still in progress.

## How it is wired
```mermaid
flowchart TD
  EXT["extract_assets.py"] --> LV["levels"]
  EXT --> AC["actors"]
  LV --> GAME["src/game"]
  AC --> GAME
  GAME --> ENG["src/engine"]
  MK["Makefile"] --> TL["tools"]
  TL --> GAME
```

## Trying it
```bash
sudo apt install -y binutils-mips-linux-gnu build-essential git pkgconf python3
git clone https://github.com/n64decomp/sm64.git
make VERSION=jp -j4
docker build -t sm64 .
```

## Cost and gotchas
A copy of the game is required (`baserom.VERSION.z64`).
The displayed CC0 licence grants no rights to Nintendo's content.

## What it is not
Not a playable game as is, nor a PC port.
No updates since early 2024.

## Alternatives
None cited in the README.

## For you
Skip it: a reverse-engineering curiosity; the game environment only matters for a specific reinforcement learning project.
