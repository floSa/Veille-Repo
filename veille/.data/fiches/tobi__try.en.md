# tobi/try

> Script that creates and finds dated experiment folders by fuzzy search.

## The problem
Trials scatter into `test`, `test2` and `/tmp`, then get lost.

## What it actually does
Terminal interface with fuzzy search and sorting by recency.
Creates folders prefixed with the date, clones a repository or a PR, creates git worktrees.
A single Ruby file with no dependencies, hooked into the shell by `try init`.

## How it is wired
```mermaid
flowchart TD
  C2["bin/try"] --> C1["try.rb"]
  C1 --> C3["lib/tui.rb"]
  C1 --> C4["lib/fuzzy.rb"]
  T1["fuzzy_test.rb"] --> C4
  T2["tui_test.rb"] --> C3
  P1["Formula et flake.nix"] --> C2
```

## Trying it
```bash
gem install try-cli
eval "$(try init)"
try redis
```

## Cost and gotchas
Free, MIT. You need Ruby; `Ctrl-D` deletes a folder, with confirmation.

## What it is not
Not a manager for real projects, as the author states.
Not an environment isolator.

## Alternatives
fzf is cited as a general approach, with no repository given.

## For you
Worth watching: handy if you chain prototypes and tech-watch clones, one-minute installation.
