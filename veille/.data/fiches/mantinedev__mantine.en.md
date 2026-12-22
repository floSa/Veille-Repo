# mantinedev/mantine

> A React **library** of components and hooks for building complete web interfaces.

## The problem
Assembling forms, modals, charts and notifications from scattered pieces takes time.

## What it actually does
`@mantine/core` offers over a hundred components, `@mantine/hooks` state and UI hooks.
Packages add forms, charts based on recharts, notifications and a command centre.
Others cover rich text, file dropzones, carousel and event calendar.
Documentation sites and Storybook are in the monorepo.

## How it is wired
```mermaid
flowchart TD
  M["packages/@mantine"] --> D["apps/mantine.dev"]
  M --> S[".storybook"]
  DO["packages/@docs"] --> D
  T["mantine-tests"] --> J["jest.config.ts"]
  SC["scripts"] --> M
```

## Trying it
No command documented in the README: it refers to the documentation site.

## Cost and gotchas
Free, MIT. Assumes a React application and its Node toolchain.

## What it is not
Not an application framework nor a screen generator.
Useless outside React.

## Alternatives
None named in the README.

## For you
Relevant when an AI dashboard outgrows Streamlit and moves to React: components and charts in one place.
