# carbon-design-system/carbon-tutorial-nextjs

> **Starting point of the Carbon tutorial** with Next.js 13, for React developers.

## The problem
Adopting a design system requires learning its components and their integration into the framework.

## What it actually does
Serves as a base for the Carbon React tutorial with the App Router.
Explains creating a Next.js application and path aliases in jsconfig.json.
The detailed instructions are outside the README.

## How it is wired
```mermaid
flowchart TD
  LY["app/layout.js"] --> PGE["app/page.js"]
  CSS["globals.css"] --> LY
  JS["jsconfig.json"] --> PGE
  NX["next.config.js"] --> LY
  PK["package.json"] --> NX
```

## Trying it
```bash
yarn create next-app
cd carbon-tutorial-nextjs
yarn dev
```

## Cost and gotchas
Node and Yarn required. Targets Next.js 13, and the last push dates from August 2024.

## What it is not
It is not the Carbon library.
It is not an up-to-date template for recent versions of Next.js.

## Alternatives
No alternative named in the README.

## For you
Skip: an aging front-end tutorial, useful only if you need to dress a demo in Carbon.
