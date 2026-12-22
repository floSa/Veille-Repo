# jetlinks/jetlinks-ui-vue

> **Vue interface of the JetLinks IoT platform, with business modules integrated by subtree.**

## The problem
Administering an IoT platform requires a web console.
Here, several business sub-repositories have to be assembled correctly.

## What it actually does
Vue application whose `src/modules` contains the business modules embedded by `git subtree`.
Vite and in-house plugins build it; nginx serves it.
The documentation is in Chinese.

## How it is wired
```mermaid
flowchart TD
  M["src/main.ts"] --> A["src/App.vue"]
  A --> L["src/layout"]
  L --> V["src/views"]
  V --> MO["src/modules"]
  MO --> API["src/api"]
  VI["vite.config.ts"] --> CF["configs/plugin"]
```

## Trying it
```bash
pnpm install
pnpm update:tsconfig
pnpm dev
pnpm build
```

## Cost and gotchas
Node 20+, pnpm 10+; `pnpm update:tsconfig` is mandatory, and updating the subtrees requires an SSH key.
After login, the menus are initialized via `/init-home`.

## What it is not
It is only the front end: the JetLinks server is not included.
No licence declared in the catalog, so reuse is not permitted by default.

## Alternatives
None named in the README.

## For you
Skip: an IoT interface without a licence, with no direct use for data or AI.
