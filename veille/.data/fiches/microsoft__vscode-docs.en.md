# microsoft/vscode-docs

> **Markdown sources of the VS Code documentation**, for readers and contributors.

## The problem
Fixing or completing the editor's documentation requires access to its sources.

## What it actually does
Contains the documentation pages, extension guides, learning paths and release notes.
Table of contents via `toc.json` files, redirects kept separately.
Images stored with Git LFS (1.6 GB).
Local preview of the site; publishing triggered by hand after review.

## How it is wired
```mermaid
flowchart TD
  DOCS["docs/"] --> TOC["docs/toc.json"]
  API["api/"] --> TOC
  LEARN["learn/"] --> TOC
  RN["release-notes/"] --> DOCS
  TOC --> PIPE[".pipelines/"]
```

## Trying it
```bash
GIT_LFS_SKIP_SMUDGE=1 git clone https://github.com/microsoft/vscode-docs.git
npm install
npm run serve
```

## Cost and gotchas
Free. Git LFS is mandatory for the images; without the skip option, the clone is heavy. Licence not identified by GitHub.

## What it is not
It is not the VS Code source code.
Publication of a merged fix has no guaranteed timeframe.

## Alternatives
- microsoft/vscode-docs-archive: history from before Git LFS.

## For you
Ignore: the documentation is read on the website, the repository is only for contributing.
