# linux-cultist/venv-selector.nvim

> **Neovim plugin to pick the Python virtual environment without restarting the editor.**

## The problem
Switching between Python projects in Neovim leaves the LSP and the terminal on the wrong environment.

## What it actually does
Detects venv, Poetry, Pipenv, Conda, Pyenv, Hatch, pipx and PEP 723 metadata with `uv`.
Configures the LSP, `VIRTUAL_ENV` or `CONDA_PREFIX`, and the debugger.
Remembers the choice per workspace.

## How it is wired
```mermaid
flowchart TD
  IN["init.lua"] --> SR["search.lua"]
  SR --> GU["gui.lua"]
  GU --> VN["venv.lua"]
  VN --> LS["lsp_gate.lua"]
  VN --> CA["cached_venv.lua"]
  VN --> LL["statusline/lualine.lua"]
```

## Trying it
No documented shell command: add `linux-cultist/venv-selector.nvim` to `lazy.nvim`, then:
```bash
# dans Neovim : :VenvSelect
```

## Cost and gotchas
Free. Neovim 0.11 minimum, `fd` or `fdfind` for the default searches, and a picker.

## What it is not
It is not an environment manager: it creates and installs nothing. The system Python is not modified.

## Alternatives
No competing plugin named in the README.

## For you
Adopt it if you develop Python in Neovim, because it avoids environment mistakes between projects.
