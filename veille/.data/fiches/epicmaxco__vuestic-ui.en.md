# epicmaxco/vuestic-ui

> **UI component library for Vue 3**, for web application developers.

## The problem
Rebuilding buttons, forms and tables for every Vue application takes time with no business value.

## What it actually does
Provides Vue 3 components, with a Vite or Nuxt project generator.
The monorepo adds a compiler, a formkit integration, documentation and a sandbox.
A sample dashboard, Vuestic Admin, uses it.

## How it is wired
```mermaid
flowchart TD
  LERNA["lerna.json"] --> UI["packages/ui"]
  COMP["packages/compiler"] --> UI
  FK["packages/formkit"] --> UI
  DOCS["packages/docs"] --> UI
  CI[".circleci/config.yml"] --> CYP["cypress.json"]
  CYP --> UI
```

## Trying it
```bash
npm create vuestic@latest
```

## Cost and gotchas
Free, Node required. About 530 open issues; Epicmax sells consulting around the library.

## What it is not
Not an application framework nor a ready-to-use back office: Vuestic Admin is a separate project.

## Alternatives
None named in the README.

## For you
Skip, unless you build a Vue interface around a model: otherwise Streamlit or equivalent covers your need better.
