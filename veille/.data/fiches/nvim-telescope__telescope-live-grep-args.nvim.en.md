# nvim-telescope/telescope-live-grep-args.nvim

> **Telescope extension** for passing ripgrep arguments during a search in Neovim.

## The problem
Telescope's live search does not let you add ripgrep filters on the fly.

## What it actually does
The input accepts arguments such as `--no-ignore`, `-t` or `--iglob` and a target folder. Actions quote the query, and shortcuts search for the word under the cursor or the selection.

## How it is wired
```mermaid
flowchart TD
  EX["live_grep_args.lua"] --> PP["prompt_parser.lua"]
  EX --> HE["helpers.lua"]
  EX --> AI["actions/init.lua"]
  AI --> QP["quote_prompt.lua"]
  SH["shortcuts.lua"] --> EX
```

## Trying it
```bash
:lua require("telescope").extensions.live_grep_args.live_grep_args()
make test
```

## Cost and gotchas
Requires Neovim, telescope.nvim and a search tool such as ripgrep. Some README headers mention CC0, but no licence is recognised in the catalogue.

## What it is not
Not a search engine of its own: it passes the arguments to the underlying command.

## Alternatives
None cited; the built-in `live_grep` is enough if filters are unnecessary.

## For you
Watch for Neovim users, as it eases searching in large repositories.
