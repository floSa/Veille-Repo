# ieedan/shadcn-svelte-extras

> **Svelte components** ready to use as a complement to shadcn-svelte.

## The problem
shadcn-svelte does not cover common components such as chat, image cropping or a file tree.

## What it actually does
Offers chat, code, emoji picker, file drop zone, natural-language date input, terminal and others.
Components are copied into your project with jsrepo.
A demo site documents each one.

## How it is wired
```mermaid
flowchart TD
  CT["content/components"] --> V[".velite"]
  V --> R["src/routes"]
  L["src/lib"] --> R
  J["jsrepo.config.ts"] --> O[".jsrepo/outputs"]
  O --> L
  M["messages"] --> R
```

## Trying it
```bash
jsrepo init @ieedan/shadcn-svelte-extras
jsrepo add button
```

## Cost and gotchas
Free, MIT. Requires a Svelte project and jsrepo. The copied code is then yours to maintain.

## What it is not
Not an automatically updated dependency nor an official shadcn-svelte product.

## Alternatives
- shadcn-svelte: the base these components complement.

## For you
Skip unless you are building a chat interface in Svelte, where the dedicated component would save time.
