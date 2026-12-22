# sveltejs/learn.svelte.dev

> **Former interactive tutorial for Svelte and SvelteKit, now archived.**

## The problem
Learning a front-end framework without a ready environment holds beginners back.
The tutorial provided an editor, preview and exercises in the browser.

## What it actually does
Lessons are folders in `content` with an initial state and a solution.
SvelteKit routes display them.
A script prepares the common bundle that runs the examples.

## How it is wired
```mermaid
flowchart TD
  C1["content/tutorial"] --> S1["src/routes"]
  S2["src/lib/utils.js"] --> S1
  S3["src/hooks.server.js"] --> S1
  T1["create-common-bundle"] --> S1
  T2["tests Playwright"] --> S1
```

## Trying it
```bash
node scripts/create-common-bundle
pnpm dev
```

## Cost and gotchas
Free; Node and pnpm required.
Archived repository, no update since 2024.

## What it is not
Not the up-to-date Svelte documentation.
Not a maintained generic tutorial engine.

## Alternatives
None named in the README.

## For you
Skip: archived and front-end centred, it only serves to see how to build an interactive tutorial.
