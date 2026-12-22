# ajeetdsouza/zoxide

> A **smarter `cd` command** that remembers frequent directories, for regular terminal users.

## The problem
Retyping long paths to the same projects wastes time every time.

## What it actually does
Records visited directories and ranks them by frequency and recency.
`z word` jumps to the best candidate, `zi` offers a choice via fzf.
Imports history from other tools (autojump, z, atuin).
Works with the main shells.

## How it is wired
```mermaid
flowchart TD
  SH["shell utilisateur"] --> ADD["cmd/add.rs"]
  SH --> Q["cmd/query.rs"]
  ADD --> DB["db/mod.rs"]
  Q --> DB
  INIT["cmd/init.rs"] --> R["shell.rs"]
  R --> SH
  SH --> F["fzf"]
```

## Trying it
```bash
curl -sSfL https://raw.githubusercontent.com/ajeetdsouza/zoxide/main/install.sh | sh
eval "$(zoxide init bash)"
z foo
```

## Cost and gotchas
You have to add the initialisation line to your shell file. Debian and Ubuntu packages lag behind; fzf 0.51 minimum for interactive selection.

## What it is not
Not a search engine: it only knows directories already visited. Read a script before running it through `curl | sh`.

## Alternatives
- autojump: cited as inspiration, importable.
- z: the original approach, as a shell script.

## For you
Adopt: an immediate daily gain for moving between repositories and experiment folders.
