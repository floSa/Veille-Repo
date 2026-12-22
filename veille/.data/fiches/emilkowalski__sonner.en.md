# emilkowalski/sonner

> **React toast notification component, with a deliberately opinionated style.**

## The problem
Writing your own temporary notifications, with stacking and animations, takes time.

## What it actually does
You place `<Toaster />` once, then call `toast()` anywhere. A central state feeds the rendering with hooks, icons and styles. A small Next.js app serves the Playwright tests.

## How it is wired
```mermaid
flowchart TD
  I["src/index.tsx"] --> S["src/state.ts"]
  I --> H["src/hooks.tsx"]
  I --> A["src/assets.tsx"]
  I --> C["src/styles.css"]
  P["test/src/app/page.tsx"] --> I
```

## Trying it
```bash
npm install sonner
npx skills add https://github.com/emilkowalski/skills --skill ask-sonner
```

## Cost and gotchas
Free. Reserved for React applications.

## What it is not
Not a complete UI library. The style is opinionated, with detailed customisation outside the README.

## Alternatives
None named in the README.

## For you
A good reflex for an AI demo in React that must signal the end of a task, with nothing at stake beyond that.
