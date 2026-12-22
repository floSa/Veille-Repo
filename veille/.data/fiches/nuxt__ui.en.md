# nuxt/ui

> **Accessible, typed Vue components** for Nuxt or Vite applications.

## The problem
Building accessible forms, tables and dialogs in Vue takes time and is often done badly.

## What it actually does
Components built on Reka UI, Tailwind CSS and Tailwind Variants.
Works as a Nuxt module or a Vite plugin in a Vue application.
Offers templates, including a chatbot with persistent history via the Vercel AI SDK and a dashboard.

## How it is wired
```mermaid
flowchart TD
  nuxt["Nuxt et Vue"] --> plug["src/plugins"]
  plug --> comp["src/runtime/components"]
  compo["src/runtime/composables"] --> comp
  theme["src/theme"] --> comp
  loc["src/runtime/locale"] --> comp
  comp --> docs["docs et playground"]
```

## Trying it
```bash
npm install @nuxt/ui tailwindcss
```

## Cost and gotchas
Free. Requires a Vue and Tailwind project; the `v4` branch differs from the v2 and v3 versions.

## What it is not
It cannot be used in React or Python.
The templates are starting points, not finished products.

## Alternatives
No alternative named in the README.

## For you
Watch: a good choice if you need to ship a chat or dashboard interface in Vue; otherwise Streamlit remains shorter.
