# lysyi3m/macos-terminal-themes

> **Collection of colour themes** for macOS Terminal.app.

## The problem
Terminal.app offers few themes and creating them by hand is tedious.

## What it actually does
One `.terminal` file per theme in `themes/`, with screenshots.
Many are ported from iTerm2 schemes.
Swift scripts convert the schemes and generate the previews.

## How it is wired
```mermaid
flowchart TD
  CONV["iterm2terminal.swift"] --> TH["themes/*.terminal"]
  TH --> PREV["generate-preview.swift"]
  PREV --> READ["README et screenshots"]
  TH --> TERM["Terminal.app"]
```

## Trying it
No documented command: clone the repository, then Terminal > Settings > Profiles > Import, and pick a file.

## Cost and gotchas
Free, but no declared licence. macOS may block a downloaded file; right-click then Open. Colour must be enabled in the shell.

## What it is not
It is not a terminal or a shell configuration.
The default macOS themes are not included.

## Alternatives
- mbadolato/iTerm2-Color-Schemes: the original collection, for iTerm2.

## For you
Skip it: pure visual comfort, no effect on work.
