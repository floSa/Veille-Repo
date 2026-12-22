# svar-widgets/core

> **More than thirty Svelte UI components with TypeScript and light and dark themes.**

## The problem
Rebuilding buttons, forms, a calendar and notifications takes time.

## What it actually does
Provides form controls, date picker, popups, tabs and side panel.
Companion components cover menu, toolbar, tasks, comments and file upload.
Themes customizable through CSS variables.

## How it is wired
```mermaid
flowchart TD
  ix["widget/src/index.ts"] --> bu["Button.svelte"]
  ix --> dp["DatePicker.svelte"]
  dp --> hl["helpers/dropdown.ts"]
  ix --> wi["Willow.svelte"]
  loc["packages/locales"] --> dp
  rt["demos/routes.js"] --> dp
```

## Trying it
```bash
vp i
vp run build
vp run start
```
These commands are for modifying the library; in use you import `@svar-ui/svelte-core`.

## Cost and gotchas
To contribute, vite-plus and pnpm workspaces are mandatory; `npm` does not work.

## What it is not
Not usable outside Svelte.
This package is neither the data grid nor the Gantt chart.

## Alternatives
No alternative repository named in the README.

## For you
Skip: your data demos will more likely use Python tools than a Svelte interface.
