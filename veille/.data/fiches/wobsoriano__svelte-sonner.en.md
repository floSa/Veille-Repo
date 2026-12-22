# wobsoriano/svelte-sonner

> A **toast notification component** for Svelte, a port of Sonner.

## The problem
Coding stacked, animated, keyboard-accessible notifications is tedious.

## What it actually does
`toast()` callable from anywhere, rendered by a `Toaster` component.
Success, error, promise and action types, themes, positions and Tailwind styling.

## How it is wired
```mermaid
flowchart TD
  IDX["index.ts"] --> TS["Toaster.svelte"]
  IDX --> ST["toast-state.svelte.ts"]
  TS --> ST
  TS --> T["Toast.svelte"]
  T --> H["helpers.ts"]
  T --> ICO["SuccessIcon.svelte"]
```

## Trying it
```bash
npm i svelte-sonner
```

## Cost and gotchas
Free. Without a `Toaster` in the app, nothing is displayed.

## What it is not
It is not a system or push notification system.
Svelte only.

## Alternatives
Sonner by Emil Kowalski: the original, if your interface is not in Svelte.

## For you
Skip unless you are building a Svelte interface for a demo tool.
