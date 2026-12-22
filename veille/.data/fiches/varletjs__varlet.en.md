# varletjs/varlet

> Vue 3 **component library** in Material Design, for mobile and desktop interfaces.

## The problem
Building consistent buttons, forms and dialogs in Vue from scratch takes a long time.

## What it actually does
More than 70 components, on-demand import, themes, dark mode, internationalisation.
Support for SSR, Nuxt and TypeScript.
Associated tooling: CLI, playground, VSCode extension, theme generator.

## How it is wired
```mermaid
flowchart TD
  cli["packages/varlet-cli"] --> ui["packages/varlet-ui"]
  play["packages/varlet-ui-playground"] --> ui
  use["packages/varlet-use"] --> ui
  vsc["packages/varlet-vscode-extension"]
  build["scripts/build.mjs"] --> cli
  rel["scripts/release.mjs"] --> ui
```

## Trying it
```bash
npm i @varlet/ui -S
pnpm add @varlet/ui
```

## Cost and gotchas
Free, MIT. Accessibility is stated as still being improved.

## What it is not
Not usable with React or Vue 2.
The test coverage above 90% is the project's claim, not verified here.

## Alternatives
None named in the README.

## For you
Skip: for a data demo, Streamlit or Gradio save you from writing a front end.
