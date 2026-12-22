# vuejs/create-vue

> **Generator of Vue projects** based on Vite, for front-end developers starting an application.

## The problem
Configuring Vite, TypeScript, the router and the tests of a Vue project by hand takes time.

## What it actually does
`index.ts` asks questions or reads flags such as `--typescript` or `--router`.
`resolveFeatures` keeps the selected options.
`renderTemplate` copies and merges the layers of the `template` folder.
The rest is delegated to Vite.

## How it is wired
```mermaid
flowchart TD
  C1["index.ts"] --> C2["resolveFeatures.ts"]
  C2 --> C3["renderTemplate.ts"]
  C3 --> C4["deepMerge.ts"]
  C3 --> T1["template/base"]
  C3 --> T3["template/config/router"]
```

## Trying it
```bash
npm create vue@latest
npm create vue@latest -- --help
npm create vue@legacy
```

## Cost and gotchas
Do not omit `@latest`, otherwise npm may use a cached version.
Vue 2 (`@legacy`) is at end of life.

## What it is not
Not a build tool: it generates the project and then steps aside.
It is not Vue CLI, which is based on webpack.

## Alternatives
- Vue CLI: the old webpack-based tool, which the README suggests leaving.

## For you
Skip: useful only for creating a Vue interface, which is outside the core of data and MLOps.
