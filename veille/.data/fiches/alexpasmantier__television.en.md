# alexpasmantier/television

> **Terminal fuzzy finder** driven by data channels configurable in TOML.

## The problem
Finding a file, a repository, a variable or a container takes a different command each time.

## What it actually does
Filters a data source in real time with a preview alongside. Files, content and git repositories are channels; you create others by declaring a source command, a preview and shortcuts. Integrates with shells (Ctrl+T, Ctrl+R) and editors.

## How it is wired
```mermaid
flowchart TD
  MN["main.rs"] --> AP["app.rs"]
  AP --> TV["television.rs"]
  CB["cable.rs"] --> CH["channels/channel.rs"]
  TV --> CH
  CH --> MT["matcher/worker.rs"]
  TV --> PV["previewer/mod.rs"]
  TV --> RN["render.rs"]
```

## Trying it
```bash
brew install television
cargo install --locked television
tv
tv text
tv git-repos
```

## Cost and gotchas
Free. The quick install goes through `curl | bash`: prefer a package manager. Channels call external commands that must be present.

## What it is not
It is not a semantic search engine or a shell replacement. A channel runs commands: review those coming from elsewhere.

## Alternatives
None named as a replacement; telescope.nvim is cited in the acknowledgements.

## For you
Handy day to day for navigating between repositories, containers and logs; a real but modest gain if you already have a fuzzy finder.
