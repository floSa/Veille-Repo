# m4xshen/hardtime.nvim

> A Neovim plugin that holds back repeated keys so you learn more efficient motions.

## The problem
You get used to hammering `hjkl`, the arrow keys and the mouse. These reflexes slow down editing without you noticing.

## What it actually does
It blocks, or merely flags, a key repeated too quickly and suggests the appropriate motion. It disables the mouse by default. The `:Hardtime report` command lists your most frequent bad habits, drawn from a local log. Thresholds, keys and hints are configurable.

## How it is wired
```mermaid
flowchart TD
  I["init.lua"] --> C["config.lua"]
  I --> U["util.lua"]
  I --> CM["command.lua"]
  I --> L["log.lua"]
  CM --> R["report.lua"]
  R --> L
```

## Trying it
No shell command. lazy.nvim declaration from the README:
```lua
{ "m4xshen/hardtime.nvim", lazy = false, dependencies = { "MunifTanjim/nui.nvim" }, opts = {} }
```

## Cost and gotchas
Free; Neovim 0.10 minimum and nui.nvim. The blocking is annoying at first; `hint` mode is gentler.

## What it is not
It is not a complete Vim tutorial. Without Neovim, it is unusable.

## Alternatives
None named in the README.

## For you
Skip it: personal editor training, with no effect on your models or pipelines.
