# swarm-game/swarm

> **2D game** where you program robots to harvest resources, written in Haskell.

## The problem
Learning to program by experimentation needs a playground with progressive goals.

## What it actually does
You write programs in a language specific to the game to explore a world and build more capable robots. Scenarios are described in YAML. The code includes a terminal interface, a web interface and a tournament server.

## How it is wired
```mermaid
flowchart TD
  UT["swarm-util"] --> SC["swarm-scenario"]
  DATA["Scénarios YAML"] --> SC
  SC --> EN["swarm-engine"]
  SC --> LA["swarm-lang"]
  EN --> TUI["swarm-tui"]
  LA --> CLI["app/game"]
  TUI --> CLI
```

## Trying it
```bash
git clone https://github.com/swarm-game/swarm.git
ghcup install ghc 9.8.2 --set
ghcup install cabal
cabal run -O0 swarm:exe:swarm
```

## Cost and gotchas
Building from source is long and requires the Haskell toolchain. The game's website offers simpler installations.

## What it is not
Not a multi-agent simulation framework for AI. The license remains to be read.

## Alternatives
None mentioned in the README.

## For you
Skip for work monitoring: an interesting game, with no documented learning interface.
