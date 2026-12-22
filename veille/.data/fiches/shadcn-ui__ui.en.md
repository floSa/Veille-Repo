# shadcn-ui/ui

> **Interface components** copied into your project, to build your own component library.

## The problem
Frozen component libraries are hard to customize; rewriting everything takes time.

## What it actually does
A CLI copies, adapts and migrates component code into the target project from a JSON registry.
A Next.js site serves the documentation, previews and registry.
The README says nothing more; these points come from analyzing the code.

## How it is wired
```mermaid
flowchart TD
  cli["index.ts"] --> add["add.ts"]
  add --> resolver["resolver.ts"]
  resolver --> registry["public/r : index.json"]
  add --> mutator["add-components.ts"]
  mutator --> project["Projet utilisateur"]
```

## Trying it
No command documented in the README: it points to ui.shadcn.com/docs.

## Cost and gotchas
Free under MIT. The copied code becomes yours: updates do not propagate through a simple version bump.

## What it is not
Not a classic dependency you import, nor a tool for Python. A JavaScript web project is required.

## Alternatives
No alternative repository named in the README.

## For you
Useful the day an AI prototype leaves Streamlit for a React front end; until then, nothing to do.
