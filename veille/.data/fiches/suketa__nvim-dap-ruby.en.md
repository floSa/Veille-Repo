# suketa/nvim-dap-ruby

> **nvim-dap extension** that configures Ruby debugging with debug.rb in Neovim.

## The problem
Wiring debug.rb to nvim-dap means writing the adapter and configurations yourself.

## What it actually does
A single Lua file declares the launch and attach configurations.
Debugs the current file, a file or the whole RSpec suite.
Integrates with Rails, including by launching the server from Neovim.

## How it is wired
```mermaid
flowchart TD
A1["lua/dap-ruby.lua"] --> B1["nvim-dap"]
B1 --> B2["debug.rb rdbg"]
A1 --> B3["RSpec"]
B2 --> C1["fichier courant"]
B2 --> C2["bin/rails server"]
```

## Trying it
```bash
bundle add debug
RUBY_DEBUG_OPEN=true RUBY_DEBUG_HOST=127.0.0.1 RUBY_DEBUG_PORT=38698 bin/rails server
```

## Cost and gotchas
Ruby, Neovim and nvim-dap required.
In case of `ECONNREFUSED`, add `require "debug/open_nonstop"` in the development environment.

## What it is not
Not a debugger in itself: it configures debug.rb.

## Alternatives
None named in the README.

## For you
Skip unless you code in Ruby under Neovim, which falls outside a Python and MLOps profile.
