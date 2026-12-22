# frappe/frappe-ui

> Vue 3 and Tailwind components with data access, for frontends connected to Frappe.

## The problem
Building a business interface means recoding components, dark theme, pagination and backend calls.

## What it actually does
More than fifty components on Reka UI, design tokens with dark mode, `useList`, `useDoc` or `useCall` composables for a Frappe backend, separate entry points for rich editor, lists and ECharts charts, and Vite plugins. An agent skill documents the library for coding assistants.

## How it is wired
```mermaid
flowchart TD
  IDX["src/index.ts"] --> CMP["src/components"]
  IDX --> CH["src/charts"]
  IDX --> DF["src/data-fetching"]
  CMP --> MOL["src/molecules"]
  TW["tailwind/tokens"] --> CMP
  VT["vite plugins"] --> IDX
  SK["skills/frappe-ui"] --> DOCS["docs/.vitepress"]
```

## Trying it
```bash
npm install frappe-ui
npx skills add https://github.com/frappe/frappe-ui/tree/main/skills/frappe-ui
```

## Cost and gotchas
Free, MIT. Requires Node 20.19 minimum, Vue 3.5 and Tailwind 3.4, but not yet Tailwind 4.

## What it is not
It is not a backend: the data composables assume a Frappe server. Outside that ecosystem, only the components remain useful.

## Alternatives
None named in the README.

## For you
Keep an eye on it if you build internal tools in Vue; without a Frappe backend, a general-purpose Vue library avoids the coupling.
