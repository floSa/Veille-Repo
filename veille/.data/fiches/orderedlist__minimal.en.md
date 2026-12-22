# orderedlist/minimal

> Clean **static theme** for GitHub Pages, supplied as plain HTML and CSS.

## The problem
Presenting a project on GitHub Pages without designing its layout.

## What it actually does
Provides the HTML page and styles of the GitHub Pages "minimal" theme.
Syntax highlighting is handled by Pygments on the GitHub Pages side.

## How it is wired
```mermaid
flowchart TD
  IDX["index.html"] --> ST["styles.css"]
  IDX --> PY["pygment_trac.css"]
  IDX --> SC["scale.fix.js"]
  RD["README.md"] -.-> IDX
```

## Trying it
No documented command.

## Cost and gotchas
Free. No licence declared according to the catalogue, and last push in 2023.

## What it is not
Not a site generator nor complete documentation.
The README describes neither configuration nor customisation.

## Alternatives
None named in the README.

## For you
Skip: a very thin README and a frozen theme; to document a project, a documentation generator is better suited.
