# marilari88/neotest-vitest

> **Vitest adapter for Neotest, to run tests from Neovim.**

## The problem
Neotest cannot discover or run Vitest tests without an adapter.

## What it actually does
Discovers test files and runs them with Vitest, including in watch mode.
`is_test_file` and `filter_dir` options for large repositories.

## How it is wired
```mermaid
flowchart TD
  A["neotest-vitest/init.lua"] --> B["util.lua"]
  A --> C["assertions/init.lua"]
  A --> S["spec/basic.test.ts"]
  B --> V["vitest.config.ts"]
  J["scripts/test"] --> H["init_spec.lua"]
  H --> A
```

## Trying it
No documented shell command: install via lazy.nvim or Packer, then `:TSInstall javascript` in Neovim.

## Cost and gotchas
Free (MIT). Requires Neovim, Neotest, Treesitter and a Vitest project.
`test.each` is poorly supported; the maintainer responds as time permits.

## What it is not
Not a standalone test runner.
Nothing for pytest.

## Alternatives
- neotest-jest: the Jest adapter, which this one is inspired by.

## For you
Skip it unless you write JavaScript with Vitest in Neovim.
