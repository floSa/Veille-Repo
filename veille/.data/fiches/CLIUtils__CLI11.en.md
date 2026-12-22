# CLIUtils/CLI11

> **Header-only C++11 command-line parser**, for C++ developers.

## The problem
Reading and validating arguments by hand in C++ is long and fragile.

## What it actually does
Options, flags, subcommands, validators, help and TOML or INI files.
Usable as a single file or precompiled to shorten compile times.
No dependency beyond C++11.

## How it is wired
```mermaid
flowchart TD
  CLI["CLI/CLI.hpp"] --> APP["App.hpp"]
  APP --> OPT["Option.hpp"]
  OPT --> VAL["Validators.hpp"]
  APP --> FMT["Formatter.hpp"]
  APP --> CFG["Config.hpp"]
  PRE["Precompile.cpp"] --> INL["impl/App_inl.hpp"]
```

## Trying it
```bash
cmake -S . -B build -DCLI11_PRECOMPILED=ON
```
Or copy `CLI11.hpp` from the latest release into your include folder.

## Cost and gotchas
Free. In header-only mode, each compilation unit recompiles the whole library.

## What it is not
Not a terminal interface library: it parses arguments.

## Alternatives
No repository is cited as better; the README compares Boost Program Options, TCLAP and argparse.

## For you
Useful only if you write a tool in C++; off topic in Python.
