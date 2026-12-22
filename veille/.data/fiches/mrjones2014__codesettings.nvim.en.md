# mrjones2014/codesettings.nvim

> **Neovim plugin** that merges a project's LSP settings into the native configuration.

## The problem
Team settings versioned for VS Code are ignored by Neovim.

## What it actually does
Reads `.vscode/settings.json`, `codesettings.json` or `lspsettings.json` at the project root.
Filters the keys according to the server schema and deep-merges them into `config.settings`.
Handles live reload, environment variables and JSON completion.
The function modifies the table passed as input.

## How it is wired
```mermaid
flowchart TD
A1["init.lua"] --> A2["config/builder.lua"]
A2 --> B1["extensions/vscode.lua"]
A2 --> B3["extensions/env.lua"]
A2 --> A3["settings.lua"]
C1["after/codesettings-schemas"] --> A3
D2["plugin/codesettings.lua"] --> A1
```

## Trying it
No shell command; inside Neovim:
```bash
# :Codesettings show
# :Codesettings files
# :checkhealth codesettings
```

## Cost and gotchas
Neovim 0.11 minimum.
If the env and vscode extensions are combined, vscode must go first.

## What it is not
Not an LSP client or a server manager.
Only some VS Code variables are interpreted.

## Alternatives
None named in the README as a direct replacement.

## For you
Keep an eye on it if your team shares VS Code Python settings and you use Neovim; otherwise not relevant.
