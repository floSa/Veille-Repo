# nvim-lua/plenary.nvim

> Lua toolbox for Neovim plugin authors: async, processes, paths, tests.

## The problem
Every plugin rewrites the same utility functions and handles async with callbacks.

## What it actually does
Offers coroutines on libuv, process launching, `pathlib`-like paths and directory traversal.
Provides a busted-style test harness, running each file in a separate Neovim.
Adds file type detection, floating windows and profiling.

## How it is wired
```mermaid
flowchart TD
  PLUG["plugin/plenary.vim"] --> TH["test_harness.lua"]
  TH --> BUS["busted.lua"]
  BUS --> LUA["luassert"]
  JOB["job.lua"] --> ASY["async"]
  CURL["curl.lua"] --> JOB
  SCAN["scandir.lua"] --> PATH["path.lua"]
```

## Trying it
```bash
nvim --headless -c "PlenaryBustedDirectory tests/plenary/ {options}"
```

## Cost and gotchas
Free, unusable outside Neovim.
The project announces end of maintenance: critical fixes only until 30 June 2026, then planned archiving.

## What it is not
Not a plugin with a visible function: it is a dependency of other plugins.
Do not choose it for new development any more.

## Alternatives
No alternative named in the README.

## For you
Skip as a new choice: it remains a dependency of plugins such as telescope, but is no longer maintained.
