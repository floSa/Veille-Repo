# CoolDude2349/Offline-HTML-Games-Pack

> **Collection of offline web games**, each in a single HTML file.

## The problem
Playing small web games without a connection or installation.

## What it actually does
Gathers the games in `offline/`, converted into standalone files by the tools in `inline-tools/`.
`single-file.html` and `file-input.html` are used to open them.
Notes for Chromebook are in `methods/`.

## How it is wired
```mermaid
flowchart TD
  A["convertfilestodatauris.py"] --> B["full_inliner.html"]
  B --> C["html-to-offline.html"]
  C --> D["offline/ jeux"]
  E["single-file.html"] --> D
  F["file-input.html"] --> D
```

## Trying it
No command documented: download the ZIP from the Code button or clone the repository.

## Cost and gotchas
Free, but inlining into one file makes the download heavier.
No licence declared, while the games probably come from third-party authors (not documented).

## What it is not
It is not a game engine or a project whose rights are established.

## Alternatives
None named in the README.

## For you
Skip, because these are games without clear rights and of no professional interest.
