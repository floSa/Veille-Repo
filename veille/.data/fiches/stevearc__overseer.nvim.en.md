# stevearc/overseer.nvim

> **Task and job manager** for Neovim, for developers.

## The problem
Running builds and tests from the editor means juggling terminals and rereading errors by hand.

## What it actually does
Detects tasks from make, npm, cargo or `.vscode/tasks.json`, runs them and tracks them in a list. Sends errors back to diagnostics and the quickfix, reruns on save and chains steps. Integrates with Neotest, DAP and lualine.

## How it is wired
```mermaid
flowchart TD
  A["plugin/overseer.lua"] --> B["commands.lua"]
  B --> C["component.lua"]
  B --> D["action_util.lua"]
  E["lua/neotest"] --> C
  F["lua/lualine"] --> B
  G["lua/resession"] --> B
```

## Trying it
```bash
git clone --depth=1 https://github.com/stevearc/overseer.nvim.git ~/.vim/bundle/
```
Then `require("overseer").setup()`, `:OverseerRun` and `:OverseerToggle`.

## Cost and gotchas
Neovim 0.11 or later (`nvim-0.x` branch otherwise). Some task runners are not supported and need a custom definition.

## What it is not
Not a continuous integration system or a pipeline orchestrator: it runs local tasks from the editor.

## Alternatives
vim-dispatch is cited as the reference for asynchronous make.

## For you
Watch: handy for launching scripts and tests if you code in Neovim, useless otherwise.
