# ForzaMods/Forza-Mods-AIO

> **In-memory mod tool** for the games Forza Horizon 4 and 5 on Windows.

## The problem
Some repetitive in-game tasks take time. This tool adds shortcuts and functions the game does not offer.

## What it actually does
A .NET WPF application that uses the memory.dll library to search for signatures in the game's memory, then installs detours that enable its functions. Downloaded as an executable or built from the solution.

## How it is wired
```mermaid
flowchart TD
  SLN["Forza-Mods-AIO.sln"] --> APP["App.xaml et App.config"]
  VAL["AIO_FH5-ver-validation.json"] --> APP
  APP --> SRC["Code source du projet"]
  KEY["AIO.snk"] --> SRC
  SRC --> JEU["Processus FH4 ou FH5"]
```

## Trying it
No documented command: download the executable marked « latest » in the releases, or open the project in a .NET IDE and run it.

## Cost and gotchas
Free, donations accepted. Requires .NET 8 and the latest version of the game. Modifying the memory of an online game may breach its terms of use and put the account at risk.

## What it is not
It is not an official product of the publishers. A game update can break the signatures, and the last push is more than a year old.

## Alternatives
None cited in the README.

## For you
Skip: a cheat or convenience tool for one specific game, with nothing to reuse for data, and risky for the player account.
