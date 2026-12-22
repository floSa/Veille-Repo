# LTSharpe/OblivionRemasteredPerformanceFix

> **Performance mod** for Oblivion Remastered, without lowering graphics settings, for players.

## The problem
The game stutters in cities, while travelling and at doors, and suffers crashes.
The usual `.ini` settings do not fix the faulty code.

## What it actually does
Loaded as `version.dll` or an OBSE64 plugin, it patches game functions in memory and spreads the work across cores.
More than 40 crash and bug fixes, each can be enabled individually.
The author's measurement: average FPS from 51 to 64, 1% low from 18 to 46, on a single machine.

## How it is wired
```mermaid
flowchart TD
  n2["core/proxy.cpp"] --> n1["core/main.cpp"]
  n3["OblivionPerfFix.ini"] --> n1
  n1 --> n4["render/submit_batch.cpp"]
  n1 --> n5["streaming/parallel_file_reads.cpp"]
  n1 --> n7["guards/trap_guard.cpp"]
  n10["tools/Run-Benchmark.ps1"] --> n9["bench/scenarios/full.json"]
```

## Trying it
No command documented for installing: you extract the zip into the game folder.
On Linux or Steam Deck:
```bash
WINEDLLOVERRIDES="version=n,b" %command%
```

## Cost and gotchas
You need the game. Some antivirus programs flag any `version.dll` mod.
A game update disables the fixes that no longer match.

## What it is not
It is not a graphics settings pack.
Gains vary with hardware; the author states that the work was done by Claude.

## Alternatives
No alternative named in the README.

## For you
Skip for work: a game mod, even if its reproducible benchmark is a good example of method.
