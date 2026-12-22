# ThePrimeagen/vim-be-good

> **Neovim mini-game plugin** for practising Vim motions and commands.

## The problem
Vim motions only become reflexes through repetition.

## What it actually does
The `:VimBeGood` command opens a menu; the runner plays the chosen game in a buffer and records statistics.
Games: relative motions, `ci{`, whack-a-cursor.

## How it is wired
```mermaid
flowchart TD
  P["plugin/vim-be-good.vim"] --> INIT["init.lua"]
  INIT --> MENU["menu.lua"]
  MENU --> RUN["game-runner.lua"]
  RUN --> BUF["buffer.lua"]
  RUN --> STAT["statistics.lua"]
  RUN --> REL["games/relative.lua"]
```

## Trying it
```bash
docker run -it --rm brandoncc/vim-be-good:stable
```

## Cost and gotchas
Free; the README requires Neovim 5.x, to be played in an empty file. The Docker image is third-party.

## What it is not
Not a Vim course; the author warns that the code was written live without care.

## Alternatives
None named in the README.

## For you
A useful distraction for getting better at Vim, unrelated to data and unmaintained.
