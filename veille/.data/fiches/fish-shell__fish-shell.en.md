# fish-shell/fish-shell

> **Interactive shell** with highlighting, suggestions and completions without configuration.

## The problem
Bash and zsh need tuning to get comfortable suggestions and completions.

## What it actually does
Suggests the rest of the command as you type and highlights syntax.
Completions, some generated from the man pages.
Configuration through a web page with `fish_config`.

## How it is wired
```mermaid
flowchart TD
  IN["input.rs"] --> T["tokenizer.rs"]
  T --> P["parser.rs"]
  P --> A["ast.rs"]
  A --> E["exec.rs"]
  E --> B["src/builtins"]
  E --> F["src/fork_exec"]
  ENV["src/env"] --> E
```

## Trying it
```bash
brew install fish
sudo apt-add-repository ppa:fish-shell/release-4
sudo apt update
sudo apt install fish
```

## Cost and gotchas
Free. On Windows, go through WSL, Cygwin or MSYS2. Building requires Rust 1.85 and CMake 3.15.

## What it is not
Not compatible with bash syntax: there are significant differences, so scripts and `.bashrc` do not carry over as they are.

## Alternatives
bash and zsh: cited as shells with similar behaviour.

## For you
Watch it: pleasant interactively, but keep bash for CI and container scripts.
