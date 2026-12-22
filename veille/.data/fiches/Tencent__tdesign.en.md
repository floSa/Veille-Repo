# Tencent/tdesign

> Main repository of Tencent's design system and its documentation, for front-end teams.

## The problem
Keeping visual consistency across products and different technologies.

## What it actually does
Contains the documentation site, shared web components and a theme generator.
The components live in separate repositories: Vue, React, mobile, Flutter, WeChat mini programs.
Design resources for Figma, Sketch and Adobe XD.

## How it is wired
```mermaid
flowchart TD
  D1["docs"] --> S4["site/plugins/tdoc"]
  S4 --> S3["site/src/pages"]
  S2["routes.ts"] --> S3
  S3 --> C3["site-components main.ts"]
  T1["generator.vue"] --> T2["color-panel et font-panel"]
  T2 --> T3["common/themes"]
```

## Trying it
No command documented in the README.

## Cost and gotchas
Free, MIT. To code, you need to go to the appropriate component repository.

## What it is not
Not the component library itself.
Not a dependency to install from this repository.

## Alternatives
- tdesign-react: for React components.
- tdesign-vue-next: for Vue 3 components.

## For you
Skip it: interface design, which serves neither data nor models.
