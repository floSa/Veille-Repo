# layui/layui

> Web interface **components** in native HTML, CSS and JavaScript, for developers who do little front-end.

## The problem
Modern front-end frameworks require a toolchain that some projects don't want.

## What it actually does
Provides forms, tables, modals, a date picker and a template engine.
A module loader assembles the components, each with its CSS.
Version 2 is documented, version 3 is in development.
The author himself says he recommends the dominant frameworks.

## How it is wired
```mermaid
flowchart TD
  L["lay.js"] --> LO["loader.js"]
  LO --> C["component.js"]
  C --> F["form.js"]
  C --> T["table.js"]
  C --> LA["layer.js"]
  CS["index.css"] --> M["css/modules"]
```

## Trying it
No documented command in the README.

## Cost and gotchas
Free, MIT, with a disclaimer to read. Documentation mostly in Chinese.

## What it is not
Not a reactive framework nor a server-side rendering solution.

## Alternatives
None named in the README.

## For you
The author points to the mainstream and the docs are in Chinese: of no interest for your demonstrators.
