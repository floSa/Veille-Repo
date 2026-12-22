# tldr-pages/tldr

> **Community help pages, centered on examples, for common commands.**

## The problem
`man` pages are long and often start with rare options.
Finding the right syntax for `tar` or `lsof` wastes time.

## What it actually does
The repository gathers Markdown pages by system and by language, with concrete examples.
Clients let you view them from the terminal, or a web client does so offline.
Scripts help contributors edit the pages, and a PDF rendering exists.

## How it is wired
```mermaid
flowchart TD
  CONTRIB["Contributeurs"] --> PAGES["pages/"]
  CONTRIB --> TR["pages.fr"]
  TOOLS["scripts/_common.py"] --> PAGES
  CLIENT["clients tldr"] --> PAGES
  PDF["scripts/pdf/render.py"] --> PAGES
```

## Trying it
```bash
pipx install tldr
brew install tlrc
tldr tar
```

## Cost and gotchas
Free. The official Node.js client has fallen behind on updates.
The README badge announces CC BY 4.0, to be confirmed in the license file.

## What it is not
Does not replace the full documentation: only common cases are covered.
A command may be missing or a translation may lag behind.

## Alternatives
- cheat.sh: aggregates several sources, including tldr-pages, in a single interface.
- navi: interactive cheatsheets to browse and run commands.
- eg: detailed, customizable examples.

## For you
Adopt it: zero cost and immediate gain on Docker, git or Linux commands used too rarely to remember.
