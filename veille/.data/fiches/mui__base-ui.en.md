# mui/base-ui

> **Unstyled, accessible React components**, by the creators of Radix, Floating UI and Material UI.

## The problem
Writing accessible menus or dialogs yourself takes a long time, and styled libraries impose their look.

## What it actually does
Provides unstyled React components, to be dressed with your own CSS.
The code is a pnpm monorepo around `packages/react` and `packages/utils`.
Regression, end-to-end and screen reader tests accompany it.

## How it is wired
```mermaid
flowchart TD
  docs["docs/src"] --> react["packages/react"]
  react --> utils["packages/utils"]
  reg["test/regressions"] --> react
  sr["test/screen-reader"] --> react
  ex["examples/vite-css"] --> react
```

## Trying it
No command in the README, which points to the Base UI documentation.

## Cost and gotchas
Free, MIT. All the styling has to be written. 476 open issues.

## What it is not
Not a ready-to-use theme like Material UI.
The README details neither the components nor the installation.

## Alternatives
No alternative repository offered in the README.

## For you
Ignore unless you are building a custom React interface for a model application; for a data demo, Streamlit or Gradio are faster.
