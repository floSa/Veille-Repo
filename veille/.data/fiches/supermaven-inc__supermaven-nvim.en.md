# supermaven-inc/supermaven-nvim

> **Neovim plugin** that displays Supermaven completions, for developers working in this editor.

## The problem
Without a plugin, the Supermaven completion service is not accessible from Neovim.
Suggestions must appear while typing and be accepted from the keyboard.

## What it actually does
It downloads the Supermaven binary, sends it buffer changes and shows suggestions as ghost text.
It also offers an nvim-cmp source, word-by-word acceptance and filters by file type.
`:Supermaven*` commands and a Lua API control start, stop and the free or Pro version.

## How it is wired
```mermaid
flowchart TD
  init["init.lua"] --> fetch["binary_fetcher.lua"]
  fetch --> handler["binary_handler.lua"]
  doc["document_listener.lua"] --> handler
  handler --> preview["completion_preview.lua"]
  handler --> cmp["cmp.lua"]
  init --> cmds["commands.lua"]
  cmds --> api["api.lua"]
```

## Trying it
No documented shell command. Installation goes through the plugin manager (lazy.nvim or packer.nvim), then `:SupermavenUseFree` in Neovim.

## Cost and gotchas
Free tier or Pro subscription tied to a Supermaven account.
The last push dates from October 2024, with 68 open issues. The default accept key may conflict with an existing configuration.

## What it is not
It is not a completion model: the plugin depends on an external binary.
Nor is it a chat assistant; the README describes only completion.

## Alternatives
No alternative named in the README.

## For you
Skip for a new install, since the plugin has not moved in over a year and depends entirely on a third-party service.
