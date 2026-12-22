# cloudflare/kumo

> Cloudflare's library of accessible React components, for web application developers.

## The problem
Handling keyboard, focus and ARIA attributes by hand on every component is slow and error-prone.

## What it actually does
React components built on Base UI, whose primitives are re-exported.
A CLI queries the component documentation.
The monorepo also holds the Astro docs site, a Figma plugin and visual checks in CI.

## How it is wired
```mermaid
flowchart TD
  K["packages/kumo"] --> D["packages/kumo-docs-astro"]
  K --> F["packages/kumo-figma"]
  D --> S["kumo-screenshot-worker"]
  K --> VR["ci/visual-regression"]
  K --> RP["ci/reporters"]
  CS[".changeset"] --> VS["ci/versioning"]
```

## Trying it
```bash
pnpm add @cloudflare/kumo
pnpm add react react-dom @phosphor-icons/react
npx @cloudflare/kumo ls
npx @cloudflare/kumo doc Button
```

## Cost and gotchas
Free, MIT. Assumes React; the Figma plugin asks for a Figma token for the optional sync.

## What it is not
Not usable outside React.
Not an application framework: only components and their styling.

## Alternatives
- Base UI: if you want the primitives without Cloudflare's styling layer.

## For you
Watch: the documentation CLI helps a coding agent, but front-end is not your core job.
