# marlonrichert/zsh-autocomplete

> A **Zsh plugin** that offers live completions as you type.

## The problem
Zsh's default completion shows nothing without pressing Tab and is painful to configure.

## What it actually does
Lists completions as you type; Tab inserts the first one.
Multi-line history search and completion of recent directories.
Configures the completion system and keyboard shortcuts.
Computes suggestions asynchronously.

## How it is wired
```mermaid
flowchart TD
  P["zsh-autocomplete.plugin.zsh"] --> M[".autocomplete__main"]
  M --> CI[".autocomplete__compinit"]
  M --> K[".autocomplete__key-bindings"]
  M --> W[".autocomplete__widgets"]
  W --> A[".autocomplete__async"]
  A --> U["Functions/Util"]
```

## Trying it
```bash
git clone --depth 1 -- https://github.com/marlonrichert/zsh-autocomplete.git
source /path/to/zsh-autocomplete/zsh-autocomplete.plugin.zsh
exec zsh
```

## Cost and gotchas
Free (MIT). Zsh 5.8 recommended. Remove any call to `compinit` from `.zshrc`; on Ubuntu, add `skip_global_compinit=1` to `.zshenv`.

## What it is not
It is not an AI assistant nor a tool for Bash.
Other plugins may override its shortcuts.

## Alternatives
None named in the README.

## For you
Watch: a real terminal comfort if you are on Zsh, with no stakes for the projects themselves.
