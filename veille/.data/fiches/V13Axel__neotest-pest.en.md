# V13Axel/neotest-pest

> **Neotest adapter** for running PHP Pest tests from Neovim.

## The problem
Neotest cannot discover or read Pest tests without an adapter.

## What it actually does
Handles Pest 2 to 4, datasets, `describe()` blocks, parallel execution.
Detects Laravel Sail and reads JUnit results.

## How it is wired
```mermaid
flowchart TD
  I["init.lua"] --> C["config.lua"]
  I --> U["utils.lua"]
  S["scripts/test"] --> D["discover_positions_spec.lua"]
  D --> I
  I --> P["tests/Pest.php"]
```

## Trying it
```lua
require('neotest').run.run()
require('neotest').run.run(vim.fn.expand('%'))
```

## Cost and gotchas
Neovim, Neotest and PHP with Pest; with Sail, the results path must be visible to the editor.

## What it is not
Not a standalone test runner nor compatible with other editors.

## Alternatives
- olimorris/neotest-phpunit: the PHPUnit adapter this project derives from.

## For you
Skip: PHP tooling, unless you maintain a Laravel project in Neovim.
