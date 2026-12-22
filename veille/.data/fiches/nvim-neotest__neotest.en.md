# nvim-neotest/neotest

> Framework for running and tracking tests in Neovim, for developers using that editor.

## The problem
Running a specific test and reading its error forces you to leave the editor.

## What it actually does
It runs the nearest test, a file or a suite, with per-runner adapters.
It shows a summary, outputs, diagnostics and statuses in the margin.
It watches files and debugs via nvim-dap.
A Python adapter exists.

## How it is wired
```mermaid
flowchart TD
  pl["plugin/neotest.lua"] --> ini["neotest/init.lua"]
  ini --> mod["client et consommateurs"]
  mod --> asy["async.lua"]
  tst["tests/unit"] --> mod
  gen["scripts/gendocs.lua"] --> doc["doc/neotest.txt"]
```

## Trying it
```lua
require("neotest").run.run()
require("neotest").run.run(vim.fn.expand("%"))
```

## Cost and gotchas
Free; nvim-nio, an adapter and often a treesitter parser are required.

## What it is not
Not a test runner in itself.
The README calls it early-stage software.

## Alternatives
None named as a replacement in the README.

## For you
Skip unless you code in Neovim: editing comfort, no effect on your pipelines.
