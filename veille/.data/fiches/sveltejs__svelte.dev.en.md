# sveltejs/svelte.dev

> **Repository of the official Svelte site and the packages it depends on, for its contributors.**

## The problem
The documentation of several Svelte projects must be brought together on a single site with tutorial, blog and playground.

## What it actually does
Monorepo containing the `apps/svelte.dev` application and the site-kit, REPL, logos, icons and gzip packages. Documentation is synced from the svelte, kit, cli and ai-tools repositories; tutorial, blog and examples are maintained here.

## How it is wired
```mermaid
flowchart TD
  WS["pnpm-workspace.yaml"] --> SITE["apps/svelte.dev"]
  SITE --> KIT["packages/site-kit"]
  SITE --> REPL["packages/repl"]
  KIT --> LOGOS["packages/logos"]
  KIT --> ICONS["packages/icons"]
  REPL --> GZIP["packages/gzip"]
```

## Trying it
```bash
pnpm install
cd apps/svelte.dev
pnpm sync-docs -p
pnpm run dev
```

## Cost and gotchas
Free. The `content/docs` pages come from other repositories: fixing them here would be lost. No license declared in the catalog.

## What it is not
It is not the Svelte framework itself. It is not a documentation site template ready for reuse.

## Alternatives
None named in the README.

## For you
Skip, unless contributing to the Svelte docs, since this is the infrastructure of a site and not a tool for a data workflow.
