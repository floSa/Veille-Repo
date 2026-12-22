# justinmk/guh.nvim

> **Neovim plugin for browsing GitHub PRs, issues and CI logs without leaving the editor.**

## The problem
Reviewing a PR or looking for a CI log forces you to switch to the browser.
Existing plugins are heavier to configure.

## What it actually does
One command, `:Guh`, opens any GitHub object, including notifications and CI logs.
Diff comments appear in a synchronized split, as diagnostics and in the quickfix.
Everything goes through the `gh` CLI; no configuration.

## How it is wired
```mermaid
flowchart TD
  CMD["plugin/guh.lua"] --> GH["lua/guh/gh.lua"]
  GH --> ST["lua/guh/state.lua"]
  ST --> PR["lua/guh/pr.lua"]
  PR --> COM["lua/guh/comments.lua"]
  HL["lua/guh/health.lua"] --> GH
  T["test/gh_spec.lua"] --> GH
```

## Trying it
```bash
nvim
# dans nvim : :lua vim.pack.add{ 'https://github.com/justinmk/guh.nvim' }
# puis : :Guh neovim/neovim#35951
```

## Cost and gotchas
Free. You need Neovim 0.13 or newer, `gh` and a GitHub account.

## What it is not
It is not a Git client: vim-fugitive is suggested for that.
The author presents it as under development and in beta.

## Alternatives
pwntester/octo.nvim: to be preferred for a more complete GitHub client, about ten times bigger according to the author.

## For you
Watch if you code in Neovim, for PR review and CI logs; otherwise irrelevant.
