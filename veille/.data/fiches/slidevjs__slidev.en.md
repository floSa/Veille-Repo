# slidevjs/slidev

> **Slides written in Markdown, for developers who present code.**

## The problem
Conventional presentation tools handle code, formulas and versioning poorly.

## What it actually does
You write the slides in Markdown, Vite serves them with instant reload.
Highlighting and live-runnable code, LaTeX, Mermaid diagrams, Vue components, presenter mode, drawing and recording.
Export to PDF, PNG or PPTX; a VS Code extension offers a preview.

## How it is wired
```mermaid
flowchart TD
  MD["Markdown"] --> P["parser/core.ts"]
  CLI["node/cli.ts"] --> P
  CLI --> V["Vite"]
  V --> APP["App.vue"]
  APP --> R["routes.ts"]
  R --> PR["presenter.vue"]
  R --> EX["export.vue"]
```

## Trying it
```bash
npm init slidev
```

## Cost and gotchas
Free. Requires Node 22.12 or later.

## What it is not
Not a drag-and-drop graphical editor: you have to write text and sometimes Vue or CSS.

## Alternatives
None named in the README.

## For you
Adopt for your technical presentations: formulas, code and diagrams live in Git with the project.
