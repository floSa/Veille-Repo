# jgthms/bulma

> **A CSS framework without JavaScript, based on Flexbox, for styling web pages.**

## The problem
Writing a layout and CSS components from scratch takes time.

## What it actually does
It ships a single `bulma.css` stylesheet, or the Sass sources to customize the variables.
The modules cover elements, components, forms and utilities.
No JavaScript is included: the logic is left to the application.

## How it is wired
```mermaid
flowchart TD
  U["sass/utilities"] --> E["sass/elements"]
  U --> C["sass/components"]
  U --> F["sass/form"]
  E --> I["sass/_index.scss"]
  C --> I
  F --> I
  I --> O["css/bulma.css"]
```

## Trying it
```bash
npm install bulma
yarn add bulma
```

## Cost and gotchas
Free. Interactions (menus, modals) have to be coded or taken from a third-party project.

## What it is not
Not an interactive component library.
The README's related projects are not all maintained.

## Alternatives
- Buefy: Vue.js components built on Bulma.
- Blazorise: Blazor components with Bulma support.

## For you
Skip: useful for quickly dressing up an internal page, but a Python demo interface does without it.
