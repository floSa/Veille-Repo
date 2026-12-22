# 2hacc/TVBox

> A **configuration file** of video sources and channels for TVBox-type players.

## The problem
A TVBox player is empty without a list of sources.

## What it actually does
Publishes oktv.json, which references sources, scripts and live channels, through several mirrors.
The README announces that the interface no longer supports TVBox and points to OK影视.

## How it is wired
```mermaid
flowchart TD
  R["README.md"] --> O["oktv.json"]
  O --> H["h/h.json"]
  O --> D["drpy/"]
  O --> L["live/live.txt"]
  O --> J["jar"]
```

## Trying it
No command: paste a mirror URL into the player.

## Cost and gotchas
Loads a jar engine and third-party scripts through mirrors you do not control.
The lawfulness of the sources is not documented.

## What it is not
Neither an application nor a streaming service.
Last push in December 2024, and the author is abandoning TVBox.

## Alternatives
Not documented in the README apart from OK影视, with no repository named.

## For you
Skip it: abandoned, content of unknown legal status and third-party code executed.
