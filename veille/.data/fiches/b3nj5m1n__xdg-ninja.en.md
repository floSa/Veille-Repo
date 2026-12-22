# b3nj5m1n/xdg-ninja

> **Shell script that spots files cluttering your $HOME and explains how to move them.**

## The problem
Many programs write their files at the root of the home folder, without following the XDG standard.

## What it actually does
The xdg-ninja.sh script compares the $HOME against JSON files that each describe one program.
For each known file, it says whether it can be moved and displays the procedure in Markdown.
A Haskell tool, xdgnj, helps create and preview these JSON files.
You can ignore some entries with an exclusion file.

## How it is wired
```mermaid
flowchart TD
  SH["xdg-ninja.sh"] --> PR["programs"]
  JS["json-schema/program.json"] --> PR
  SRC["haskell/src"] --> LIB["haskell/lib"]
  LIB --> PR
  FL["flake.nix"] --> SH
  MK["Makefile"] --> SH
```

## Trying it
```bash
git clone https://github.com/b3nj5m1n/xdg-ninja
cd xdg-ninja
./xdg-ninja.sh
```

## Cost and gotchas
Requires a POSIX shell, jq and find; glow is optional for rendering.
The Homebrew version is old: you must install from HEAD.

## What it is not
It moves nothing by itself: it reports and advises. It only knows the programs described in its files.

## Alternatives
- antidot: another source of XDG rules cited by the README.

## For you
Keep it at hand to clean up a development machine, since it is risk-free, without however touching your job.
