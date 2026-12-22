# saadeghi/daisyui

> CSS **component library** as a Tailwind plugin, for web developers.

## The problem
With Tailwind alone, every button or modal requires a long chain of classes to repeat.

## What it actually does
Provides component classes, utilities and themes compiled into npm and CDN packages.
Generation happens at build time, with no component execution in the browser.
Also ships skills and plugins for AI-assistant editors.

## How it is wired
```mermaid
flowchart TD
  C["src/components/button.css"] --> P["functions/plugin.js"]
  TH["themes/light.css"] --> TP["themePlugin.js"]
  I["index.js"] --> P
  P --> TP
  B["build.js"] --> G["generatePlugins.js"]
  G --> D["bundle/daisyui.js"]
```

## Trying it
No command documented in the README: usage is described on the official site.

## Cost and gotchas
Free library, MIT-licensed, which assumes Tailwind CSS. The site also offers a store.

## What it is not
Not React or Vue components with logic: styling only. Without Tailwind, the main benefit disappears.

## Alternatives
None named in the README.

## For you
Skip: for a data prototype, tools such as a Python interface are enough, and this only serves a custom web front end.
