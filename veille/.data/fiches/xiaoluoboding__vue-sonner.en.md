# xiaoluoboding/vue-sonner

> **Toast notifications for Vue and Nuxt**, a port of Sonner aimed at front-end developers.

## The problem
Coding stackable, accessible, swipeable notifications takes time.

## What it actually does
A `Toaster` component and a `toast` function: success, error, action, promise, custom component. Themes, positions, Tailwind styles, keyboard shortcut. Nuxt module.

## How it is wired
```mermaid
flowchart TD
  I["index.ts"] --> S["state.ts"]
  I --> T["Toaster.vue"]
  S --> T
  T --> TO["Toast.vue"]
  TO --> H["hooks.ts"]
  M["src/module.ts"] --> P["runtime/plugin.ts"]
```

## Trying it
```bash
pnpm install vue-sonner
```

## Cost and gotchas
Free. Import `vue-sonner/style.css` under Vue 3. 55 open issues, last push late 2025.

## What it is not
Not a complete component library. Useless outside Vue.

## Alternatives
- sonner: the original, for React.

## For you
Skip unless you have a Vue interface: data demos rarely go that way.
