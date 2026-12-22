# Kong/kongponents

> **Kong's Vue interface components, reusable in other web applications.**

## The problem
Recoding buttons and tables for every application creates inconsistencies.

## What it actually does
Vue components with theming and types, documented with VitePress.
An MCP server, a Nuxt module and a CLI also expose them.

## How it is wired
```mermaid
flowchart TD
  I["components/index.ts"] --> B["KButton.vue"]
  I --> T["KTableView.vue"]
  B --> TH["defineKongponentsTheme.ts"]
  MC["mcp/server.ts"] --> D["docs/components"]
  N["nuxt/index.ts"] --> I
  C["cli/index.ts"] --> I
```

## Trying it
```bash
pnpm commit
```
This is the contribution command; installation is described in the external documentation.

## Cost and gotchas
Free (Apache-2.0). Requires a Vue project.
Designed first for Kong's needs.

## What it is not
Not tied to the Kong gateway at runtime.
Useless outside Vue.

## Alternatives
None named in the README.

## For you
Skip: front-end components, unless you are building a Vue interface; the documentation MCP server is an idea worth noting.
